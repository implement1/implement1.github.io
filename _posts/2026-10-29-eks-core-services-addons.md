<!-- VIDEO_ID: PLACEHOLDER -->
# The Five Add-Ons a Production EKS Cluster Can't Ship Without

A managed EKS control plane gives you a Kubernetes API and nothing else — no ingress, no DNS, no autoscaling, no logs, no metrics. The gap between "cluster exists" and "cluster serves traffic" is a standard bundle of core services. Here's the bundle, deployed via Terraform + Helm, and what its 2026-era equivalents look like.

## The classic five

**1. ALB Ingress Controller** (today: AWS Load Balancer Controller)
Watches `Ingress`/`Service` objects and reconciles ALBs/NLBs. This is also where the VPC subnet tags pay off — the controller finds `kubernetes.io/role/elb` subnets itself. Without it, "deploy an app" means "manually create a load balancer."

**2. external-dns**
Reconciles `Ingress` and `Service` annotations into Route 53 records. Combined with the ALB controller, `kubectl apply -f ingress.yaml` becomes fully self-service: load balancer *and* DNS record appear without a ticket.

**3. Cluster Autoscaler** (today: Karpenter for most use cases)
Watches pending pods and scales node ASGs. In 2022 this was the default; today Karpenter usually wins — faster provisioning, workload-aware instance selection, and the bin-packing that cut my clusters' EC2 spend ~30%. Cluster Autoscaler is still fine for static node groups; know both.

**4. Fluent Bit / FluentD DaemonSet -> CloudWatch**
Container stdout/stderr vanishes when a pod dies unless you ship it. The DaemonSet pattern (one agent per node) is still correct; the destination may now be S3, OpenSearch, or a third-party backend instead of CloudWatch.

**5. CloudWatch agent / metrics pipeline**
Node-level CPU/memory/disk plus container-level metrics. Today's equivalents: Managed Prometheus + Grafana, or Datadog — same job, richer query layer.

## Deployed as code, not console

All five install as Helm releases managed by Terraform — pinned chart versions, `values` in version control, and `helm_release` dependencies so, e.g., external-dns waits for the cluster's OIDC provider to exist. That ordering is the unglamorous part modules handle for you.

## The piece that changed most: IAM for pods

These controllers need AWS permissions (ALB controller -> EC2/ELB APIs, external-dns -> Route 53). The module era used **IRSA** — IAM Roles for Service Accounts via the cluster's OIDC provider — annotating the K8s service account:

```yaml
eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/external-dns
```

IRSA still works, but **EKS Pod Identity** is now the paved path: an agent and an association instead of OIDC provider plumbing, simpler to audit. Either way, the principle holds — *pod-scoped* least privilege, never node-instance permissions.

## Takeaway

"Core services" is the difference between an EKS cluster and an EKS *platform*: ingress, DNS, scaling, logs, metrics, and pod-level IAM. Standardize the bundle once, version it like a product, and every new cluster ships operational from the first `apply`.
