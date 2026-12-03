# SOLUTION — Lab 02: Multi-Cloud Application Deployment

Reference solution for
[lab-02-multi-cloud-deployment.md](https://github.com/ai-infra-curriculum/ai-infra-senior-engineer-learning/blob/main/lessons/mod-205-multi-cloud/exercises/lab-02-multi-cloud-deployment.md).

The engineer-tier version is "deploy the same image on EKS and
GKE." The senior-tier responsibility is to pick a **traffic
pattern** (active/active vs. active/passive vs. federated) first,
then build only the glue that pattern needs — global DNS, image
registry, replicated state, identity to in-cloud services. The
module SOLUTION (Decision 1) is explicit that most multi-cloud
failures come from not picking.

## 1. Solution overview

Deploy an inference service on both AWS (EKS) and GCP (GKE),
fronted by a global DNS / health-checked load balancer, sharing
one container image registry, with model artifacts replicated
one-way from a master object store. Database/state is
single-master by design (module SOLUTION Decision 3).

Reference pattern for this lab: **active/active with a global
DNS-based load balancer and one-way artifact replication**.

Pieces:

| Concern | AWS side | GCP side | Shared |
|---|---|---|---|
| Compute | EKS cluster ([EKS docs](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)) | GKE cluster ([GKE docs](https://cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview)) | — |
| Ingress | AWS Load Balancer Controller ([LBC docs](https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/)) | GKE Gateway / Ingress ([GKE Gateway docs](https://cloud.google.com/kubernetes-engine/docs/concepts/gateway-api)) | — |
| DNS / global LB | — | — | Route 53 + health checks ([Route 53 docs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-types.html)), or Cloudflare / NS1 |
| Image registry | — | — | ECR + pull-through cache **or** GAR with cross-cloud pull ([ECR pull-through](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html), [Artifact Registry docs](https://cloud.google.com/artifact-registry/docs)) |
| Model artifacts | S3 (master) | GCS (replica via Storage Transfer Service) | ([Storage Transfer Service docs](https://cloud.google.com/storage-transfer/docs)) |
| Secrets | AWS Secrets Manager ([docs](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)) | GCP Secret Manager ([docs](https://cloud.google.com/secret-manager/docs)) | Materialized into pods via CSI drivers |
| Identity | IRSA ([docs](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)) | Workload Identity Federation ([docs](https://cloud.google.com/iam/docs/workload-identity-federation)) | Per-cloud; no cross-cloud key export |
| Observability | — | — | Prometheus + remote-write to shared TSDB (see mod-207) |

## 2. Worked answer or implementation

### 2a. Decide the traffic pattern

Write this into `README.md` before writing any YAML:

> This deployment is **active/active**. Both clouds serve
> production traffic. State (model artifacts) is **one-way
> replicated from AWS (master) to GCP (replica)**. If AWS is
> down, GCP continues serving reads from the most recent
> replicated artifacts; writes queue until AWS returns.

This single paragraph forecloses the two failure modes that
kill multi-cloud projects: trying to make every cloud writable
(split-brain) and trying to make the deployment "cloud agnostic"
instead of "deliberately bi-cloud."

### 2b. EKS and GKE cluster baselines

Both are driven by Terraform, using the official modules
([terraform-aws-modules/eks](https://github.com/terraform-aws-modules/terraform-aws-eks),
[terraform-google-modules/kubernetes-engine](https://github.com/terraform-google-modules/terraform-google-kubernetes-engine)):

- Private-only API endpoint; nodes in private subnets.
- CoreDNS, kube-proxy, VPC CNI (AWS) / GKE Dataplane V2 (GCP)
  at current channel versions.
- Managed node groups with GPU taints if the workload is
  inference on accelerators (ties into mod-203).
- Cluster autoscaler (EKS) or node-auto-provisioning (GKE)
  enabled and bounded.

Versions must match within one minor across clouds; drift on
Kubernetes API behavior is a real source of "works on EKS,
breaks on GKE" bugs.

### 2c. Shared image registry

Two viable shapes:

- **ECR as the master, GKE pulls directly.** Configure a GCP
  `ImagePullSecret` with ECR login credentials refreshed by a
  cronjob that calls `aws ecr get-login-password`. Works but
  the credential rotation job is a failure point.
- **GAR with cross-cloud replication.** Build once, push to
  GAR, replicate to ECR via a CI step. This is the reference —
  the build pipeline knows about both registries; the clusters
  each pull from "their" registry.

```yaml
# .github/workflows/build.yml (excerpt)
- name: Build
  run: docker build -t $IMAGE .
- name: Push GAR
  run: |
    gcloud auth configure-docker us-docker.pkg.dev
    docker push us-docker.pkg.dev/$PROJECT/mc/$IMAGE
- name: Push ECR
  run: |
    aws ecr get-login-password --region us-east-1 \
      | docker login --username AWS --password-stdin $ECR_HOST
    docker tag us-docker.pkg.dev/$PROJECT/mc/$IMAGE $ECR_HOST/mc/$IMAGE
    docker push $ECR_HOST/mc/$IMAGE
```

Pull-through caches ([ECR docs](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html),
[GAR docs](https://cloud.google.com/artifact-registry/docs/pull-through-cache))
can be substituted on either side for upstream public images.

### 2d. Model artifact replication

The inference service reads model artifacts from an object
store. Master lives in S3; GCS is a replica.

```hcl
# aws.tf
resource "aws_s3_bucket" "models" {
  bucket = "mc-models-${var.aws_account_id}"
}
resource "aws_s3_bucket_versioning" "models" {
  bucket = aws_s3_bucket.models.id
  versioning_configuration { status = "Enabled" }
}
```

GCP Storage Transfer Service pulls from S3 on a schedule and
on object-change events
([STS source-S3 docs](https://cloud.google.com/storage-transfer/docs/source-s3)):

```hcl
# gcp.tf
resource "google_storage_bucket" "models" {
  name          = "mc-models-${var.gcp_project}"
  location      = "US"
  storage_class = "STANDARD"
  versioning { enabled = true }
}

resource "google_storage_transfer_job" "s3_to_gcs" {
  description = "Mirror S3 models bucket -> GCS"
  transfer_spec {
    object_conditions { include_prefixes = ["models/"] }
    aws_s3_data_source {
      bucket_name = aws_s3_bucket.models.id
      aws_access_key {
        access_key_id     = var.sts_aws_access_key_id
        secret_access_key = var.sts_aws_secret_access_key
      }
    }
    gcs_data_sink { bucket_name = google_storage_bucket.models.name }
    transfer_options {
      delete_objects_unique_in_sink              = false
      overwrite_objects_already_existing_in_sink = true
    }
  }
  schedule {
    schedule_start_date { year = 2026 month = 1 day = 1 }
    start_time_of_day   { hours = 0 minutes = 0 seconds = 0 nanos = 0 }
  }
}
```

One-way replication is a deliberate choice; multi-master object
storage is not what STS or S3 Replication provides. If a model
lands in GCS first, promote it to S3 first and let STS carry
it back.

### 2e. Workload identity (both sides)

No long-lived cloud keys inside pods. On AWS, IRSA maps a
Kubernetes ServiceAccount to an IAM role via OIDC
([IRSA docs](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)).
On GCP, Workload Identity Federation (preferred over legacy
Workload Identity) maps the GKE service account to a GCP
service account via the OIDC issuer
([WIF docs](https://cloud.google.com/iam/docs/workload-identity-federation)).

```yaml
# EKS SA
apiVersion: v1
kind: ServiceAccount
metadata:
  name: inference
  namespace: prod
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::<acct>:role/inference-s3-read
```

```yaml
# GKE SA (Workload Identity)
apiVersion: v1
kind: ServiceAccount
metadata:
  name: inference
  namespace: prod
  annotations:
    iam.gke.io/gcp-service-account: inference-gcs-read@<project>.iam.gserviceaccount.com
```

Each SA has **read-only** access to its own cloud's artifact
bucket. There is no cross-cloud credential inside either pod.

### 2f. Kubernetes manifests (shared, via Kustomize)

One `base/` directory, two `overlays/` for aws and gcp. The
overlays override only the cloud-specific bits — image
reference, ingress class, SA annotation. Trying to parameterize
these with Helm values or in-container `IF cloud == aws` logic
is the lowest-common-denominator trap the module SOLUTION
Decision 2 warns against.

```
k8s/
  base/
    deployment.yaml
    service.yaml
    kustomization.yaml
  overlays/
    aws/
      kustomization.yaml       # patches image, ingress, SA
      ingress.yaml             # class=alb
    gcp/
      kustomization.yaml
      ingress.yaml             # gatewayClass=gke-l7-global-external-managed
```

Deployment uses:

- `topologySpreadConstraints` across zones.
- `podAntiAffinity` across nodes.
- Readiness probe that checks model-loaded status, not just
  `:8080/health` — a cold pod should not take traffic.
- Resource requests sized to the P95 observed in load tests.

### 2g. Global DNS and health-checked failover

Route 53 (or Cloudflare/NS1) with latency- or weighted-routing
and health checks per record
([Route 53 health checks](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-types.html)):

```hcl
resource "aws_route53_record" "api_aws" {
  zone_id  = var.zone_id
  name     = "api.example.com"
  type     = "A"
  set_identifier = "aws"
  alias {
    name                   = aws_lb.api.dns_name
    zone_id                = aws_lb.api.zone_id
    evaluate_target_health = true
  }
  latency_routing_policy { region = "us-east-1" }
  health_check_id = aws_route53_health_check.api_aws.id
}

resource "aws_route53_record" "api_gcp" {
  zone_id  = var.zone_id
  name     = "api.example.com"
  type     = "CNAME"
  set_identifier = "gcp"
  ttl      = 60
  records  = [google_compute_global_address.api.address]  # or LB FQDN
  latency_routing_policy { region = "us-west-2" }
  health_check_id = aws_route53_health_check.api_gcp.id
}
```

The health check path (`/ready`) must verify downstream
dependencies (model loaded, object store reachable) — a
200 on `/` while the model is unloaded serves 500s and
health-flaps.

### 2h. Observability (reference, implemented in mod-207)

Each cluster runs Prometheus with `remote_write` to a shared
long-term store (Mimir / Grafana Cloud / Thanos). A single
Grafana reads from the shared store and tags series with
`cluster` and `cloud` labels. Without this, "it's slow in one
cloud" is unanswerable. See
[mod-207 exercise-01](../../mod-207-observability-sre/exercise-01/SOLUTION.md).

## 3. Validation steps

1. CI pipeline builds once, pushes to both ECR and GAR; both
   image digests match.
2. `kubectl get pods -n prod` on both clusters shows the
   inference deployment `Ready`; both overlays applied via the
   same commit SHA.
3. `curl -H "Host: api.example.com" https://<aws-lb>/ready`
   returns `200` with the model digest in the response body;
   same on `<gcp-lb>`. Both digests match the latest promoted
   artifact.
4. `curl https://api.example.com/predict` (via the global DNS)
   round-robins (or latency-routes) to both clouds; use
   repeated `curl` with `-k --resolve api.example.com:443:<nameserver>`
   or inspect `X-Served-By` headers emitted by the app.
5. Trigger a synthetic failure on the AWS side (scale the
   deployment to 0): within one health-check interval
   (`30 s` with `2` failures = 60 s typical), Route 53 removes
   the AWS record and 100% of traffic lands on GCP.
6. Promote a new model into S3; Storage Transfer Service job
   mirrors it to GCS within the configured interval; both
   clusters load the new model on next pod cycle.
7. Pods have no static cloud credentials in their environment
   (`kubectl exec … env | grep -i -E 'AWS_|GOOGLE_'` shows only
   the OIDC-provided tokens).
8. Terraform plan on a clean clone: `No changes` on both sides.

## 4. Rubric / review checklist

| # | Check | Weight |
|---|---|---|
| R1 | Written traffic pattern decision (active/active vs. active/passive vs. federated) at the top of the exercise `README.md` | 10 |
| R2 | EKS and GKE clusters stood up via official Terraform modules with matching Kubernetes minor versions | 10 |
| R3 | Image build pushes to both registries from a single CI pipeline; same digest verified on both sides | 10 |
| R4 | Model artifacts replicated one-way from master to replica (S3 → GCS) via Storage Transfer Service or equivalent | 10 |
| R5 | Workload identity used on both sides (IRSA + WIF); no long-lived cloud keys in pods | 15 |
| R6 | Kustomize overlays encode only cloud-specific differences; base is shared | 10 |
| R7 | Global DNS with health-checked failover (not round-robin only); health check verifies model readiness | 10 |
| R8 | Readiness probe gates traffic on model-loaded state, not just HTTP 200 | 5 |
| R9 | Validation evidence of failover: taking down one cloud drains traffic within one health-check interval | 10 |
| R10 | Observability remote-write wired on both clusters into a shared store (or explicit pointer to mod-207 lab) | 10 |

Pass threshold: **80/100**. R1 (pattern decision) and R5
(identity) are must-haves — a deployment with no written
pattern is unmaintainable, and shared cloud keys in pods are
a security incident waiting to happen.

## 5. Common mistakes

1. **"Cloud agnostic" chart.** Helm charts that try to look the
   same on EKS and GKE drift into lowest-common-denominator
   use of each cloud (generic Ingress instead of ALB or Gateway;
   no cloud-specific storage class). Overlays with per-cloud
   patches are the honest shape.
2. **Pod-level cross-cloud credentials.** A workload with S3
   credentials pulled from GCP Secret Manager, or vice versa,
   defeats both identity systems. Each pod should only speak
   to its own cloud.
3. **Two-way model replication.** Treating S3 and GCS as
   mirrors with STS one direction and S3 Replication the other
   produces infinite-loop updates and divergence. One master,
   one replica, one direction.
4. **DNS TTL 300.** Fine for stable deployments, catastrophic
   for failover — clients cache the dead record. TTL 30-60 for
   the failover-sensitive records.
5. **Health check = `GET /`.** Returns 200 while the pod has no
   model loaded. Health check must verify application
   readiness, not Kubernetes readiness.
6. **One image build per cloud.** Build once, tag twice. Two
   builds mean two digests, and "the service behaves
   differently on GCP" becomes unprovable.
7. **No cost attribution tags.** Multi-cloud bills with no
   per-service tagging means the ops cost of being multi-cloud
   is a mystery. Add tags now; see
   [exercise-03](../exercise-03/SOLUTION.md).
8. **Skipping the readiness delay on pod cycle.** When GKE
   nodes scale up, the new pods take traffic before the model
   is in RAM; P99 latency spikes for the first few seconds of
   every scale event. Pre-warm by setting `startupProbe` to
   gate on model load.

## 6. References

Primary (official project documentation):

- Amazon EKS User Guide —
  <https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html>
- Google Kubernetes Engine overview —
  <https://cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview>
- AWS Load Balancer Controller —
  <https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/>
- GKE Gateway controller —
  <https://cloud.google.com/kubernetes-engine/docs/concepts/gateway-api>
- Route 53 health checks —
  <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-types.html>
- ECR / Artifact Registry —
  <https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html>,
  <https://cloud.google.com/artifact-registry/docs>
- Storage Transfer Service (S3 → GCS) —
  <https://cloud.google.com/storage-transfer/docs/source-s3>
- IAM Roles for Service Accounts (EKS) —
  <https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html>
- Workload Identity Federation (GCP) —
  <https://cloud.google.com/iam/docs/workload-identity-federation>
- Kustomize —
  <https://kubectl.docs.kubernetes.io/references/kustomize/>

Security and governance context:

- NIST AI Risk Management Framework — MANAGE 2.2 (deployment
  risk management) and MAP 4.1 (third-party/cloud-dependency
  identification) —
  <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS — AML.T0025 (model exfiltration via accessible
  storage) is the risk one-way replication helps contain —
  <https://atlas.mitre.org/>
- OWASP Machine Learning Security Top 10 — ML06 (AI supply
  chain) applies to the shared image registry path —
  <https://owasp.org/www-project-machine-learning-security-top-10/>

Local context:

- Module rationale: `modules/mod-205-multi-cloud/SOLUTION.md`
  — Decisions 1 (traffic pattern), 3 (data master), 5
  (per-cloud identity) drive this exercise.
- Prerequisite: [exercise-01](../exercise-01/SOLUTION.md) —
  cross-cloud network path.
- Downstream: [exercise-03](../exercise-03/SOLUTION.md) (cost
  attribution of what you just deployed),
  [exercise-05](../exercise-05/SOLUTION.md) (DR drill against
  this topology).
