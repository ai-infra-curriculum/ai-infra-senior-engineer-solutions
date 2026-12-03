# SOLUTION — Lab 03: Multi-Cloud Cost Analysis

Reference solution for
[lab-03-cost-analysis.md](https://github.com/ai-infra-curriculum/ai-infra-senior-engineer-learning/blob/main/lessons/mod-205-multi-cloud/exercises/lab-03-cost-analysis.md).

The engineer-tier version is "export billing CSVs and make a
dashboard." The senior-tier responsibility is to produce a
unified cost model that **compares like-for-like across clouds**,
separates the cost of being multi-cloud from the cost of the
workload itself, and surfaces the decision inputs the module
SOLUTION's trade-off section depends on — "doubled ops,"
"data egress," "unused reservations." Without that model, the
multi-cloud discussion is anecdote, not analysis.

## 1. Solution overview

Produce a cost-analysis artifact with three parts:

1. **Unified cost export.** Normalize AWS Cost and Usage Report
   (CUR 2.0) and GCP Cloud Billing BigQuery export into a
   single columnar dataset
   ([AWS CUR 2.0 docs](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html),
   [GCP Cloud Billing export to BigQuery](https://cloud.google.com/billing/docs/how-to/export-data-bigquery)).
2. **Tag/label hygiene.** A cost-allocation tag/label schema
   that both clouds enforce, so every line item rolls up to a
   service/team/environment.
3. **Decision outputs.** Four specific numbers a senior reader
   needs to recommend "stay multi-cloud" vs. "consolidate":
   - Unit cost per inference request per cloud.
   - Monthly cross-cloud egress $.
   - Monthly unused committed-use discount $ per cloud.
   - "Multi-cloud tax": shared services (observability, CI,
     identity sync) ÷ total workload cost.

The reference implementation lands normalized data in a shared
BigQuery dataset, builds the decision outputs as views, and
publishes a Looker Studio or Grafana dashboard. AWS Cost
Explorer alone cannot answer these questions because it does
not see GCP spend; GCP's Cloud Billing reports symmetrically
cannot see AWS. The joined dataset is the point.

## 2. Worked answer or implementation

### 2a. Enable the raw exports

**AWS — Cost and Usage Report (CUR 2.0)** in Parquet, hourly,
to an S3 bucket in the billing account
([AWS CUR 2.0 setup](https://docs.aws.amazon.com/cur/latest/userguide/cur-create.html)):

```hcl
resource "aws_cur_report_definition" "cur2" {
  report_name                = "mc-cur2"
  time_unit                  = "HOURLY"
  format                     = "Parquet"
  compression                = "Parquet"
  additional_schema_elements = ["RESOURCES", "SPLIT_COST_ALLOCATION_DATA"]
  s3_bucket                  = aws_s3_bucket.billing.bucket
  s3_region                  = "us-east-1"
  s3_prefix                  = "cur2"
  additional_artifacts       = ["ATHENA"]
  refresh_closed_reports     = true
  report_versioning          = "OVERWRITE_REPORT"
}
```

`SPLIT_COST_ALLOCATION_DATA` adds EKS per-pod cost attribution
([AWS SCA docs](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/sca-overview.html))
— without it, your Kubernetes cost is a lump sum against the
EC2 line.

**GCP — Cloud Billing export to BigQuery** (Standard + Detailed
usage) ([GCP export docs](https://cloud.google.com/billing/docs/how-to/export-data-bigquery)):

```hcl
# Enable in the Cloud Billing console or via the API:
# BillingAccounts.updateBillingAccountBillingSettings
# dataset location = US, table = gcp_billing_export_resource_v1_<account>
resource "google_bigquery_dataset" "billing" {
  dataset_id = "billing_export"
  location   = "US"
}
```

Detailed export adds resource-level labels; the standard
export does not. Turn on detailed.

### 2b. Tag/label schema (enforce before you measure)

Four tags/labels, all mandatory, all machine-enforced:

| Key | Values | Enforcement |
|---|---|---|
| `service` | e.g., `inference-api`, `training-pipeline` | Terraform Sentinel/OPA, GKE / EKS policy |
| `team` | e.g., `ml-platform`, `data-eng` | Same |
| `env` | `prod`, `staging`, `dev` | Same |
| `cost_center` | finance code | Required by finance |

Enforcement:

- **AWS** — organization SCP that denies `ec2:RunInstances`,
  `s3:CreateBucket`, etc., when the four tags are absent
  ([AWS tag policies + SCP docs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies.html)).
  AWS tag policies make the key list required; combine with
  an SCP for the deny.
- **GCP** — Organization Policy `constraints/compute.requireLabel`
  for Compute Engine; `labels` enforced on GKE via namespace
  resource quota and Kyverno/Gatekeeper admission
  ([GCP Organization Policy](https://cloud.google.com/resource-manager/docs/organization-policy/overview)).
- **Kubernetes** — namespace-level labels copied to pod-level
  via Kyverno `mutateExisting` + validate policy, so split
  cost allocation picks them up.

Cost-allocation tags are **not retroactive** on either cloud.
Enforce first, backfill second.

### 2c. Normalize into a single BigQuery dataset

Load AWS CUR Parquet into BigQuery via the BigQuery Data
Transfer Service for S3, or via a scheduled copy
([BQ Data Transfer for S3](https://cloud.google.com/bigquery/docs/dts-s3)).
The unified schema:

```sql
CREATE TABLE billing.unified AS
SELECT
  'aws'                                          AS cloud,
  bill_billing_period_start_date                 AS billing_period,
  line_item_usage_start_date                     AS usage_start,
  line_item_product_code                         AS service,
  line_item_usage_type                           AS usage_type,
  resource_tags_user_service                     AS tag_service,
  resource_tags_user_team                        AS tag_team,
  resource_tags_user_env                         AS tag_env,
  line_item_usage_amount                         AS usage_qty,
  pricing_unit                                   AS usage_unit,
  line_item_unblended_cost                       AS cost_usd
FROM `project.billing.aws_cur2_mc`
WHERE line_item_line_item_type = 'Usage'
UNION ALL
SELECT
  'gcp',
  invoice.month,
  usage_start_time,
  service.description,
  sku.description,
  (SELECT value FROM UNNEST(labels) WHERE key = 'service'),
  (SELECT value FROM UNNEST(labels) WHERE key = 'team'),
  (SELECT value FROM UNNEST(labels) WHERE key = 'env'),
  usage.amount,
  usage.unit,
  cost
FROM `project.billing_export.gcp_billing_export_resource_v1_XXX`;
```

Field mapping notes:

- `line_item_unblended_cost` (AWS) vs. `cost` (GCP) are
  comparable — both are post-discount but pre-credits. If the
  analysis needs credits folded in, add `line_item_net_unblended_cost`
  (AWS) and `(cost + SUM(credits.amount))` (GCP) as a second
  column, not a replacement.
- AWS reports by hour; GCP by usage event. Aggregate both to
  day for cross-cloud trending.
- "Service" strings differ (`AmazonEC2` vs. `Compute Engine`).
  Maintain a `service_normalized` mapping table for comparisons.

### 2d. Decision outputs

**D1 — Unit cost per inference request per cloud.**

Requires app-emitted request counts in the same TSDB as spend:

```sql
WITH spend AS (
  SELECT cloud, DATE(usage_start) AS d,
         SUM(cost_usd) AS daily_cost_usd
  FROM billing.unified
  WHERE tag_service = 'inference-api'
  GROUP BY cloud, d
),
requests AS (
  SELECT cloud, d, SUM(requests) AS daily_requests
  FROM metrics.inference_requests_daily
  GROUP BY cloud, d
)
SELECT spend.cloud, spend.d,
       spend.daily_cost_usd,
       requests.daily_requests,
       spend.daily_cost_usd / NULLIF(requests.daily_requests, 0)
         AS cost_per_request_usd
FROM spend JOIN requests USING (cloud, d);
```

Senior readers want this expressed as "P50 / P95 cost per
request over the trailing 28 days per cloud," not a single
monthly average.

**D2 — Cross-cloud egress $.**

```sql
SELECT billing_period,
       cloud,
       SUM(cost_usd) AS egress_usd
FROM billing.unified
WHERE (cloud = 'aws' AND usage_type LIKE '%DataTransfer-Out-Bytes%')
   OR (cloud = 'gcp' AND LOWER(service) = 'networking'
       AND LOWER(usage_type) LIKE '%egress%')
GROUP BY billing_period, cloud
ORDER BY billing_period DESC;
```

Both clouds publish egress pricing tables
([AWS data transfer pricing](https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer),
[GCP network egress pricing](https://cloud.google.com/vpc/network-pricing)).
Egress dominates the multi-cloud bill once replication volume
is nontrivial — this is the number that justifies or kills
dedicated interconnect (module SOLUTION Decision 4).

**D3 — Unused committed-use / reserved-instance $.**

AWS exposes unused reservation hours via CUR fields
`reservation_unused_quantity` and `reservation_unused_recurring_fee`
([AWS CUR data dictionary — reservation](https://docs.aws.amazon.com/cur/latest/userguide/dataset-columns.html)).
GCP commits waste is derived from
`gcp_billing_export_resource_v1` + the `commitments` dataset —
GCP publishes a worked query template
([GCP CUD analysis](https://cloud.google.com/billing/docs/how-to/visualize-committed-use-discounts)).

**D4 — "Multi-cloud tax."**

Shared services (observability platform, CI, identity sync)
divided by total workload cost:

```sql
WITH shared AS (
  SELECT SUM(cost_usd) AS shared_cost
  FROM billing.unified
  WHERE tag_service IN ('observability', 'ci', 'identity-sync')
),
total AS (
  SELECT SUM(cost_usd) AS total_cost FROM billing.unified
)
SELECT shared.shared_cost / total.total_cost AS multicloud_tax_ratio
FROM shared CROSS JOIN total;
```

The module SOLUTION's "higher operational cost" trade-off is
honest only if someone measures this. A 15-25% tax ratio is
a common observed range in practitioner writeups — but the
grader does not expect a specific number, only the method.

### 2e. Dashboard

Looker Studio reading the BigQuery views, or Grafana with the
BigQuery and CloudWatch datasources
([Grafana BigQuery datasource](https://grafana.com/grafana/plugins/grafana-bigquery-datasource/)).
Six tiles:

1. Daily spend per cloud, 90-day trend.
2. Spend by `tag_service`, top 10.
3. Cost-per-request per cloud (D1), 28-day P50/P95.
4. Monthly egress $ per cloud (D2).
5. Unused commits / reservations $ per cloud (D3).
6. Multi-cloud tax ratio over time (D4).

## 3. Validation steps

1. CUR 2.0 is landing hourly Parquet into the billing S3
   bucket (last partition within last 2 h).
2. GCP Billing Export Detailed table shows yesterday's rows in
   BigQuery.
3. `SELECT COUNT(*) FROM billing.unified WHERE tag_service IS NULL`
   is under 1% of rows and trending down — tagging policies are
   working.
4. The four decision views (D1-D4) all return non-empty
   results; schemas pass `dbt test` (or equivalent) for
   not-null / unique constraints.
5. Unit-test the normalization: pick a known S3 line item and
   a known GCE line item from the raw exports and confirm the
   joined row in `billing.unified` has the correct cost,
   service, and tags.
6. A deliberately-untagged EC2 instance **fails to launch**
   (SCP + tag policy reject); a deliberately-untagged GCE
   instance fails to launch (Organization Policy reject).
7. The dashboard renders the six tiles with plausible values;
   totals on the "daily spend" tile reconcile to the AWS and
   GCP billing console numbers within 1% for the same day.

## 4. Rubric / review checklist

| # | Check | Weight |
|---|---|---|
| R1 | CUR 2.0 (Parquet, hourly, with `SPLIT_COST_ALLOCATION_DATA`) enabled and landing | 10 |
| R2 | GCP Cloud Billing **Detailed** export to BigQuery enabled with labels | 10 |
| R3 | Unified schema joining AWS and GCP into one table/view; service-name normalization table exists | 10 |
| R4 | Four-tag/label schema (`service`, `team`, `env`, `cost_center`) enforced by policy on both clouds | 15 |
| R5 | D1 (cost per request) computed and compared across clouds with at least P50/P95 | 10 |
| R6 | D2 (cross-cloud egress $) computed per month, per cloud | 10 |
| R7 | D3 (unused reservation / CUD $) computed per cloud | 10 |
| R8 | D4 (multi-cloud tax ratio) computed and documented with definition | 10 |
| R9 | Dashboard renders all four decision outputs; reconciliation to billing console within 1% documented | 10 |
| R10 | Write-up names at least one decision the numbers change (e.g., "egress $ > $X/mo justifies Direct Connect") | 5 |

Pass threshold: **80/100**. R4 (tagging) is a must-have: without
enforced tags, every other number is an estimate. R3 (unified
schema) is the artifact that distinguishes "spreadsheet
analysis" from "repeatable platform."

## 5. Common mistakes

1. **Reading each cloud's console and calling it analysis.**
   AWS Cost Explorer and GCP Reports are per-cloud by design.
   Comparison requires joined data; eyeballing two consoles
   introduces month-boundary and timezone errors.
2. **Comparing `unblended_cost` on AWS to `cost + credits` on
   GCP.** Both tables have two or three cost columns; pick one
   convention (pre-credit, pre-discount) and document it.
3. **Backfilling tags with the console's "allocation tags"
   checkbox and expecting retroactive data.** Cost-allocation
   tags are forward-only. Prior months remain untagged.
4. **Measuring "egress" as just `DataTransfer-Out`.** That
   captures internet egress but misses inter-region and
   inter-AZ transfer on AWS, and symmetric categories on GCP.
   Define the egress of interest (cross-cloud specifically)
   and filter on both usage_type **and** the destination
   region/service.
5. **Forgetting Kubernetes split-cost.** Without
   `SPLIT_COST_ALLOCATION_DATA` on AWS and GKE cost allocation
   on GCP ([GKE cost allocation docs](https://cloud.google.com/kubernetes-engine/docs/how-to/cost-allocation)),
   the Kubernetes line is one bucket and per-service cost is
   impossible.
6. **Sampling.** Both billing exports are complete, not sampled.
   Analysts coming from metrics backgrounds sometimes
   downsample "for speed"; you lose reconciliation.
7. **Ignoring data-transfer discounts.** Volume discounts and
   private-connectivity egress pricing differ sharply from
   public-internet egress. Include the pricing tier in the
   model or your egress number is high.
8. **Counting the "multi-cloud tax" of shared services as
   workload cost.** Then nothing looks like overhead and the
   trade-off discussion in the module SOLUTION has no numbers.
   Isolate it in `tag_service IN ('observability','ci',…)`.

## 6. References

Primary (official project documentation):

- AWS Cost and Usage Reports (CUR 2.0) —
  <https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html>
- AWS Split Cost Allocation Data (EKS) —
  <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/sca-overview.html>
- AWS tag policies and organizations —
  <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies.html>
- GCP Cloud Billing export to BigQuery —
  <https://cloud.google.com/billing/docs/how-to/export-data-bigquery>
- GCP visualize committed-use discounts —
  <https://cloud.google.com/billing/docs/how-to/visualize-committed-use-discounts>
- GKE cost allocation —
  <https://cloud.google.com/kubernetes-engine/docs/how-to/cost-allocation>
- GCP Organization Policy —
  <https://cloud.google.com/resource-manager/docs/organization-policy/overview>
- BigQuery Data Transfer Service (S3) —
  <https://cloud.google.com/bigquery/docs/dts-s3>
- AWS data transfer pricing —
  <https://aws.amazon.com/ec2/pricing/on-demand/#Data_Transfer>
- GCP VPC network pricing —
  <https://cloud.google.com/vpc/network-pricing>

Security and governance context:

- NIST AI Risk Management Framework — MEASURE 1.1 (metrics and
  measurement of system attributes) — unit cost and egress are
  measurement obligations for an AI system, not a nice-to-have —
  <https://www.nist.gov/itl/ai-risk-management-framework>
- OWASP Machine Learning Security Top 10 — ML06 (AI supply
  chain) depends on knowing where spend lands across clouds —
  <https://owasp.org/www-project-machine-learning-security-top-10/>

Local context:

- Module rationale: `modules/mod-205-multi-cloud/SOLUTION.md`
  — the "trade-offs we deliberately accepted" section only
  holds up if measurement like this exists.
- Prerequisite: [exercise-02](../exercise-02/SOLUTION.md) — the
  workload whose unit cost you measure.
- Related: [mod-208 exercise-05](../../mod-208-iac-gitops/exercise-05/SOLUTION.md)
  — IaC program context into which these tag policies plug.
