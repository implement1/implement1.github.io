# Proving Multi-Agent Delegation Offline: Why Schema-Valid Synthesis Is Not Enough

A multi-agent incident workflow can return clean, schema-valid JSON claiming input from three specialists while never actually delegating to them. If your CI gate only checks the commander's final answer, you are grading a self-report.

While wiring a Docker Agent (`v1.115.0`) incident-response team onto a Terragrunt service catalog (`implement1/terraform-aws-service-catalog` and `implement1/agentic-devops-docker-lab`), I split verification into two layers: deterministic guardrails around the model, and an offline verifier that proves specialist delegation directly from the NDJSON event stream.

## The workflow chain

The pipeline connects three GitHub Actions workflows:

1. `terragrunt-plan.yml` pins Terragrunt `v0.87.3` and validates changed `terragrunt.hcl` units on every PR.
2. `agent-pr-quality.yml` builds a bounded PR inventory (file paths and line counts only — no raw patches) via `integrations/tf_lab_adapter.py`, runs `agents/pr-quality.agent.yaml`, and gates the result before commenting.
3. `agent-incident-response.yml` fires on `workflow_run` when the Terragrunt plan gate fails. It assembles an incident packet (including `gh run view --log-failed` tail), runs `agents/incident-team.agent.yaml` (a root commander dispatching `pipeline-analyst`, `app-health-analyst`, and `runbook-compliance` via `background_agents`), and runs offline verification before treating the output as actionable.

To test the chain end to end, PR #4 introduced an intentionally invalid Terragrunt include in `examples/for-production/infrastructure-live/prod/us-west-2/prod/data-stores/rds/terragrunt.hcl`, forcing the plan gate to fail and trigger the incident-response workflow.

## Separating four verdicts instead of one

A single "agent passed" check hides failure modes. `scripts/verify_incident.py` evaluates the recorded `stream.ndjson` with zero extra model calls and produces four independent verdicts:

| Verdict | What it checks |
|---|---|
| `FORMAT` | Root commander final output is exactly one bare JSON object |
| `SCHEMA` | Output validates against the `incident-commander` contract |
| `GATE` | Policy gate approves the status (`synthesized` or `needs-review`) and marks it actionable |
| `DELEGATION` | Every required specialist returned a real finding in the event stream — not just a roster entry or dispatch acknowledgment |

A "real finding" is defined strictly: a JSON object with at least two keys. Plain text, empty output, rejections, or `"task started"` acknowledgments do not count.

```python
REQUIRED = {"pipeline-analyst", "app-health-analyst", "runbook-compliance"}

def is_finding(text: str) -> bool:
    """A real specialist finding = a JSON object with at least two fields.
    Plain text, an acknowledgment string, empty, or a rejection are NOT findings."""
    try:
        obj = json.loads(text)
    except (json.JSONDecodeError, TypeError):
        return False
    return isinstance(obj, dict) and len([k for k in obj]) >= 2
```

For background agents, `run_background_agent` returns a `task_id` immediately while the finding arrives later via `view_background_agent` with `Status: completed` and a `--- Output ---` section. `check_delegation()` tracks that lifecycle explicitly and fails closed if a task was dispatched without completing, if a specialist was denied, or if the commander's `contributions` map names a specialist with no backing finding:

```python
contrib_mismatch = []
if isinstance(commander, dict) and isinstance(commander.get("contributions"), dict):
    contrib_mismatch = sorted(k for k in commander["contributions"] if k not in returned)
ok = (
    (not absent)
    and (not acked)
    and (not activity_nofind)
    and (not denied)
    and (not contrib_mismatch)
)
```

Overall `PASS` requires all four verdicts. A well-formatted, schema-valid synthesis with missing or unverified delegation is rejected.

## Grounding contributions against specialist output

Even when a specialist completes, the commander could ignore its output and hallucinate a summary. `scripts/correlate_delegation.py` links each specialist's `agent_task_*` dispatch to its completed `view_background_agent` output and compares normalized tokens against `contributions[<specialist>]`:

```python
ft, ct = _tokens(comp[1]), _tokens(contrib)
overlap = ft & ct
grounded = len(overlap) >= 3
```

If any required specialist lacks a completed finding or fewer than three tokens overlap between the returned finding and the commander's attribution, correlation fails offline with no additional LLM call.

## Two unexpected failures caught during validation

Building the deterministic test harness (`22` unit tests and a `7`-case replay suite in `agentic-devops-docker-lab`) turned up two subtle issues before any production run:

1. **`docker agent run --dry-run` is not a strict schema linter.** In testing, `--dry-run` accepted a deliberately bogus toolset name without failing. Rather than trusting `--dry-run` alone, `test_configs.test_only_known_toolsets` checks every declared toolset name directly against `docker agent toolsets`.
2. **Over-broad secret denylists break infrastructure PRs.** `lib/triage_lib.py` intentionally over-rejects fields matching credential patterns (`secret`, `token`, `api_key`, `AKIA...`, etc.). On real Terraform/AWS PRs, that tripped on the AWS service name `"Secrets Manager"`. Commit `4c84888` fixed the false positive by scrubbing known safe service names before applying the denylist:

```python
_SAFE_SERVICE_NAMES = re.compile(r"secrets?\s+manager", re.IGNORECASE)

def contains_secret(text: object) -> bool:
    if not isinstance(text, str):
        return False
    scrubbed = _SAFE_SERVICE_NAMES.sub("svc", text)
    return any(rx.search(scrubbed) for rx in _SECRET_PATTERNS)
```

## Why it matters

Multi-agent workflows fail in ways single-agent prompts do not: partial fan-out, silent tool denials, orphaned background tasks, and plausible-looking syntheses that fabricate team consensus. Keeping extraction, redaction, schema validation, policy gating, and delegation correlation in deterministic Python outside the model makes those failure modes testable without spending model tokens — and stops an incident pipeline from treating an unverified summary as ground truth.

## What I would change at scale

- **Signed tool-call envelopes.** Parsing `view_background_agent` stdout markers works for a single runtime version (`v1.115.0`), but structured event IDs tying dispatch, completion, and synthesis together would survive CLI output format changes.
- **Semantic grounding beyond token overlap.** The 3-token overlap threshold catches obvious fabrication cheaply; for high-severity incidents, checking structured evidence references (error codes, resource ARNs, line numbers) would make grounding tighter without needing an LLM judge.
- **Separate read/write identities.** Keep the incident-response workflow strictly read-only (`contents: read`, `actions: read`) and require a human-approved gate before any remediation PR or apply runs.
