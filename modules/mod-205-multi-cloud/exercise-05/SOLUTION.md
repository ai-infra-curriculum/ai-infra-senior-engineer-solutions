# SOLUTION — Lab 05: Multi-Cloud Disaster Recovery Drill

Reference solution for
[lab-05-disaster-recovery-drill.md](https://github.com/ai-infra-curriculum/ai-infra-senior-engineer-learning/blob/main/lessons/mod-205-multi-cloud/exercises/lab-05-disaster-recovery-drill.md).

The engineer-tier version of this is "test a failover." The
senior-tier responsibility is to run a **drill with defined RTO
and RPO, pre-registered success criteria, and a signed-off
runbook that a future on-call can execute without the drill
author present.** A drill without those three things is a demo.

## 1. Solution overview

Run a disaster-recovery drill against the multi-cloud
application stood up in [exercise-02](../exercise-02/SOLUTION.md).
Deliverables:

1. A **DR plan** document with named objectives: Recovery Time
   Objective (RTO), Recovery Point Objective (RPO), failure
   scenarios covered, out-of-scope scenarios.
2. A **runbook** per scenario, each with pre-checks, step-by-step
   failover, step-by-step failback, and validation.
3. A **drill execution record** — timestamps, observed
   RTO/RPO, deviations from the runbook, action items.
4. A one-page **retrospective** written within 72 hours.

The drill pattern follows the industry convention of staged
severity: **Table-top → Walk-through → Partial → Full**
([AWS DR whitepaper: "Disaster recovery of workloads on AWS"](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html),
[Google SRE Workbook, Chapter 5 "Post-mortem culture"](https://sre.google/workbook/postmortem-culture/)
is the retrospective frame; the staged drill shape is a
widely-used practitioner pattern, not an official taxonomy —
if the exact AWS or Google label matters, treat this as
practitioner guidance not an official standard).

RTO/RPO conventions follow AWS's DR tiering —
Backup/Restore → Pilot Light → Warm Standby → Multi-site
active/active — with the specific objectives numbered per
tier in the AWS whitepaper
([AWS DR tiers](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)).

## 2. Worked answer or implementation

### 2a. Objectives (write these first)

The reference pattern for this module's app (active/active
inference, one-way artifact replication) maps to **Multi-site
active/active**:

| Objective | Target | Measured as |
|---|---|---|
| RTO | ≤ 60 s | Time from AWS-side failure injection to 100% of traffic served by GCP side at pre-failure latency |
| RPO | ≤ 5 min | Max age of model artifacts on GCP when AWS write path dies; ties to Storage Transfer Service scheduling |
| Error-budget consumed during drill | ≤ 10% of the week's budget | Burn-rate measured against the SLO defined in `mod-207 exercise-02` |

If the deployment is active/passive instead, the RTO target
is minutes-to-hours and the runbook adds a DNS-swap step that
does not exist for active/active.

### 2b. Scenarios the drill covers

Minimum four scenarios. In-scope:

1. **AZ loss in the active cloud.** Should be invisible — the
   deployment is zone-redundant inside each cloud.
2. **Regional loss in the active cloud.** The other cloud
   serves all traffic.
3. **Object-store (model artifact) corruption on the master.**
   S3 object version restore + STS resync; test with a
   known-bad artifact promoted into S3.
4. **Control-plane loss in one cloud (Kubernetes API, Route
   53 unreachable).** Verify the global load balancer
   health-check behavior is correct — a *control-plane*
   outage with *data-plane* healthy must not failover
   (optional advanced scenario if time permits).

Out-of-scope (document explicitly; "we didn't test" is honest,
"we tested" without having tested is dangerous):

- Simultaneous bi-cloud outage (not a reasonable failure
  mode for the deployment's resilience class).
- Data corruption on the master that replicates to the replica
  before detection — requires a longer RPO plan and point-in-time
  recovery that this module does not build.
- Regional outage lasting long enough to require rebuild
  from backup in the surviving cloud.

### 2c. Runbook template

Each scenario runbook follows this shape:

```
# Runbook: [Scenario name]

## Severity and objectives
- SEV:        [SEV1/SEV2]
- RTO target: [value]
- RPO target: [value]

## Pre-checks (before declaring failover)
1. Is the issue the scenario it looks like? [commands to confirm]
2. Is the other cloud healthy? [dashboards + commands]
3. Is DNS healthy? [commands]

## Failover steps
1. [action]  — expected effect: [effect]
2. ...

## Validation (did it work?)
1. Synthetic test: [curl + expected response]
2. Prometheus query: [query + expected range]
3. User-visible: [what does a customer see]

## Communication
- Status page update: [template]
- Internal: [channel + template]

## Failback
1. [action]
2. ...

## Roll-forward (if failback is unsafe)
- Document why and remain on the surviving cloud.
```

### 2d. Worked runbook: regional loss in AWS (scenario 2)

```markdown
# Runbook: AWS us-east-1 regional loss

## Severity and objectives
- SEV: SEV1
- RTO: 60 s
- RPO: ≤ 5 min (model artifacts)

## Pre-checks
1. AWS status page for us-east-1 — are affected services listed?
2. `curl -sS https://<aws-lb>/ready` returns non-200 or times
   out from three vantage points (bastion GCP, bastion AWS
   us-west-2, personal device).
3. `curl -sS https://<gcp-lb>/ready` returns 200.
4. In Grafana (mod-207 dashboard): GCP side request rate stable,
   latency stable.

## Failover steps
1. (Automatic) Route 53 health check marks AWS record unhealthy
   after `(failure-threshold * request-interval) = 60 s`
   ([Route 53 health checks docs](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-types.html));
   DNS removes the AWS IP. **No action required.**
2. Verify with `dig api.example.com @8.8.8.8` — only the GCP
   record returned.
3. If automatic removal has not occurred within 120 s, manually
   set the AWS Route 53 record weight to 0:
   `aws route53 change-resource-record-sets --change-batch @disable-aws.json`
4. Stop the Storage Transfer Service job to avoid replicating
   partial writes if AWS recovers briefly:
   `gcloud transfer jobs update <job> --status=DISABLED`

## Validation
1. `watch -n 5 curl -sS https://api.example.com/predict` — 100%
   of responses served from GCP (`X-Served-By: gcp`), latency
   P95 within 10% of baseline.
2. Prometheus: `sum by (cloud) (rate(http_requests_total[1m]))`
   shows AWS = 0, GCP = pre-failure total.
3. Error budget burn: single-window burn rate stays under 14.4x
   (see mod-207 exercise-02 SLO burn-rate alert thresholds).

## Communication
- Status page: "Regional issue in one of our clouds; service
  is operating normally from our failover region."
- Internal: SEV1 incident channel opened; drill lead posts
  start timestamp.

## Failback
1. Confirm AWS region is healthy (AWS status page + synthetic
   on AWS LB returns 200 for 10 consecutive minutes).
2. Re-enable the Storage Transfer Service job.
3. Wait for one full STS cycle to complete.
4. Restore the AWS Route 53 record weight / un-disable it.
5. Watch the traffic shift back; verify both clouds green.

## Roll-forward
If the AWS environment is suspected compromised (not merely
outaged), do not failback. Continue on GCP; rebuild AWS from
Terraform in us-west-2 and shift traffic there instead.
```

### 2e. Failure injection methods

You need controllable, undoable failure injection. Options:

- **Route 53 health-check override** — point the health-check
  path to a URL that returns 500 on demand (feature flag).
- **Security group / firewall deny** — add a deny-all rule
  for the health-check source IPs on the AWS LB SG.
  Revert by removing the rule.
- **Scale deployment to 0** — the application-level failure
  injection; forces readiness probes to fail without touching
  infra.
- **AWS Fault Injection Service (FIS)** for AZ-level realism
  ([AWS FIS docs](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html)).
  GCP equivalent: deliberately-set `maintenance mode` on a
  node pool to drain pods.

Never: unplug production, DROP DATABASE, or delete a VPC "to
see what happens." A drill that is irreversible is an outage.

### 2f. Drill execution — timeboxing

Allocate 2 hours; most of it is pre-checks, debriefing, and
scribing, not actual failover. The failover itself should be
10-30 minutes. Timebox layout:

| Minute | Activity |
|---|---|
| 0-10 | Pre-checks; announce start in channel; scribe starts |
| 10-20 | Inject failure; Route 53 auto-failover observed |
| 20-40 | Validate per runbook; capture metrics |
| 40-55 | Failback per runbook; confirm steady state |
| 55-75 | Debrief: what went wrong, timings vs. target |
| 75-120 | Draft retrospective; file action items |

### 2g. Retrospective template

Blameless, follow the SRE Workbook pattern
([Postmortem Culture — SRE Workbook](https://sre.google/workbook/postmortem-culture/)):

```markdown
# Drill: Regional loss, 2026-12-10

## Objectives vs. observed
| Metric | Target | Observed |
|---|---|---|
| RTO | 60 s | 72 s |
| RPO | 5 min | 3 min 10 s |
| Error budget consumed | ≤ 10% | 6% |

## Timeline
10:00 — Drill start announced
10:05 — SG deny rule applied to AWS LB
10:05:12 — First failed Route 53 health check
10:06:24 — AWS record removed from Route 53 response
10:07 — DNS caches drain; last AWS-served request at 10:07:12
...

## What went well
- Route 53 auto-failover hit the RTO within 20% of target
- Scribe + lead handoff happened cleanly

## What surprised us
- Client TTL caching added 12 s to end-user visible RTO even
  though DNS updated in 60 s
- One synthetic probe falsely paged (pager fatigue finding)

## Action items (owner + due date)
- AI-1  Reduce `api.example.com` TTL to 30s   — @netops   — due 2026-12-17
- AI-2  Fix synthetic probe false positive    — @sre      — due 2026-12-24
- AI-3  Codify SG-deny FIS experiment         — @sre      — due 2026-12-31
```

## 3. Validation steps

A drill is validated by the artifacts it produces, not by the
server being up (the server is always up on both clouds
anyway — that's the point of active/active).

1. DR plan document exists; names RTO, RPO, scenarios in/out
   of scope.
2. One runbook per scenario; each has pre-checks, failover
   steps, validation, communication, failback, roll-forward.
3. Drill is executed on a scheduled date with scribe and
   lead identified in advance.
4. Execution record captured: timestamps of every step,
   observed RTO/RPO, deviations.
5. Retrospective written within 72 hours; action items have
   owners and due dates in the ticket tracker, not just the
   document.
6. Action items from the prior drill are closed or
   re-explained in the new drill (accountability chain).
7. At least one scenario was executed at the "Partial"
   severity tier (failure injection against a real
   production-equivalent environment), not only table-top.

## 4. Rubric / review checklist

| # | Check | Weight |
|---|---|---|
| R1 | DR plan names RTO and RPO as specific numbers, not "fast" / "recent" | 10 |
| R2 | At least four scenarios covered; in-scope and out-of-scope documented | 10 |
| R3 | Each scenario has a runbook with pre-checks, failover, validation, communication, failback, roll-forward | 15 |
| R4 | Failure injection uses reversible mechanisms (SG rule, FIS, flag); no destructive actions | 10 |
| R5 | Drill executed on a planned date with scribe and lead assigned | 5 |
| R6 | Observed RTO and RPO recorded with timestamps | 10 |
| R7 | Retrospective written within 72 hours; follows blameless pattern | 10 |
| R8 | Action items have owners and due dates in a tracker, not just prose | 10 |
| R9 | Prior-drill action items reconciled (closed, or carried with explanation) | 5 |
| R10 | At least one scenario executed as "Partial" (real injection), not only table-top | 10 |
| R11 | Error-budget impact of the drill measured against SLO (ties into mod-207 ex-02) | 5 |

Pass threshold: **80/100**. R3 (runbooks) and R6 (observed
timings) are must-haves — a drill without a reusable runbook
is a demo; a drill without recorded timings has no evidence
the RTO is achievable.

## 5. Common mistakes

1. **"We tested it" without numbers.** Observing that a
   failover happened without measuring how long it took is
   not a test. RTO/RPO are numbers; drills produce numbers.
2. **Only table-top drills.** Walking through a runbook in a
   room finds obvious gaps but misses everything that depends
   on real system behavior — DNS caching, client retry
   storms, cold-cache P99. At least one Partial drill per
   quarter is table stakes.
3. **Destructive injection.** Deleting the EKS cluster "to
   test" is not a drill, it's an outage. Reversible mechanisms
   only.
4. **No scribe.** The person running the failover cannot also
   be writing down timestamps. Split the role.
5. **Retrospective action items with no owner.** "Someone
   should look at the TTL" is noise. Named owner + due date
   or it does not exist.
6. **Drill cadence slips, then disappears.** Quarterly is the
   floor for a production system. If the drill is missed, the
   calendar entry rolls forward, not back. Skipping two in a
   row means the runbooks are rotting.
7. **Testing the easy scenario forever.** The region-swap
   scenario is drilled; the "corrupted model propagates to
   replica" scenario is never drilled because it's uncomfortable.
   Rotate the scenario set.
8. **Treating client-side TTL as "someone else's problem."**
   End-user RTO is server failover + DNS TTL + client cache +
   HTTP keepalive. Measure the one that matters to the user.
9. **Failing back to a region that wasn't verified healthy.**
   "AWS says it's fixed" is not evidence; synthetic probes on
   the recovered region for 10+ minutes before failback.

## 6. References

Primary (official project documentation):

- AWS — "Disaster Recovery of Workloads on AWS" whitepaper —
  <https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html>
- AWS DR options in the cloud (tiers) —
  <https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html>
- AWS Fault Injection Service —
  <https://docs.aws.amazon.com/fis/latest/userguide/what-is.html>
- AWS Route 53 health checks —
  <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/health-checks-types.html>
- Google SRE Workbook — Postmortem Culture —
  <https://sre.google/workbook/postmortem-culture/>
- Google SRE Book — Managing Incidents —
  <https://sre.google/sre-book/managing-incidents/>
- GCP Disaster Recovery planning guide —
  <https://cloud.google.com/architecture/dr-scenarios-planning-guide>

Security and governance context:

- NIST AI Risk Management Framework — MANAGE 4.1 and MANAGE
  2.4 (post-deployment monitoring, incident response for AI
  systems) are the framework slots a DR drill fulfills —
  <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS — AML.T0029 (Denial of ML Service) is one
  failure mode the drill must cover; resilience to disruption
  is a security property, not only an availability one —
  <https://atlas.mitre.org/>
- OWASP Machine Learning Security Top 10 — ML06 (AI supply
  chain) and ML05 (Model Theft) both have DR-adjacent
  implications when cross-cloud artifact stores are in play —
  <https://owasp.org/www-project-machine-learning-security-top-10/>

Local context:

- Module rationale: `modules/mod-205-multi-cloud/SOLUTION.md`
  — the active/active vs. active/passive decision determines
  which RTO/RPO numbers are reasonable for this drill.
- Prerequisite: [exercise-02](../exercise-02/SOLUTION.md) —
  the deployment under drill.
- Related SLO + burn-rate work: `mod-207-observability-sre/exercise-02`
  — the error-budget framework the drill consumes against.
- Incident-response program context: `mod-207-observability-sre`
  module solution.
