# SOLUTION — Lab 01: AWS-GCP VPN Connection

Reference solution for
[lab-01-aws-gcp-vpn.md](https://github.com/ai-infra-curriculum/ai-infra-senior-engineer-learning/blob/main/lessons/mod-205-multi-cloud/exercises/lab-01-aws-gcp-vpn.md).

The engineer-tier version of this lab is "click two VPN wizards and
ping an instance." The senior-tier responsibility is to connect
two cloud VPCs in a way that is **routed, redundant, encrypted,
and reproducible** — because this VPN is the floor every other
multi-cloud exercise in the module stands on. If the VPN is
clicked in by hand, nothing downstream is reproducible.

## 1. Solution overview

Connect an AWS VPC and a GCP VPC with a site-to-site IPsec VPN
built from the two cloud-native managed services:

- **AWS Site-to-Site VPN** on a Virtual Private Gateway (VGW)
  or a Transit Gateway (TGW)
  ([AWS Site-to-Site VPN User Guide](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)).
- **GCP HA VPN** on a Cloud Router, with BGP for dynamic
  routing ([GCP HA VPN overview](https://cloud.google.com/network-connectivity/docs/vpn/concepts/overview)).

Both sides must agree on:

- **IPsec/IKE parameters** (IKEv2, AES-256-GCM, SHA-2, DH group
  recommended).
- **BGP session** carrying the opposite side's RFC 1918 prefixes,
  so routes stay current when subnets are added.
- **Non-overlapping CIDRs** — the single most common cause of
  "VPN is up but traffic black-holes."

HA shape: **two tunnels per side, four tunnels total** — AWS
Site-to-Site VPN is two-tunnel by construction
([AWS VPN components](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html));
GCP HA VPN is two-interface by construction
([GCP HA VPN topology](https://cloud.google.com/network-connectivity/docs/vpn/concepts/topologies)).
Pairing them yields four tunnels with the 99.99% SLA GCP
publishes for its side
([GCP HA VPN SLA](https://cloud.google.com/network-connectivity/docs/vpn/concepts/overview#ha-vpn)).

Everything below is driven from Terraform. Clicking the AWS
wizard produces a config that is impossible to audit and
impossible to redeploy to a second region; the point of the
senior-tier lab is the IaC, not the ping.

## 2. Worked answer or implementation

### 2a. Address plan (decide this first)

CIDR overlap is the #1 failure mode. Pick non-overlapping
RFC 1918 blocks for each VPC before writing any Terraform:

| Side | VPC CIDR | Subnets (example) |
|---|---|---|
| AWS us-east-1 | `10.10.0.0/16` | `10.10.1.0/24` (priv), `10.10.2.0/24` (priv) |
| GCP us-central1 | `10.20.0.0/16` | `10.20.1.0/24` (priv), `10.20.2.0/24` (priv) |

Reserve one additional non-overlapping `/16` for each future
region or cloud. Adding a block later costs a VPC recreate on
AWS; do it once.

### 2b. Terraform providers and shared variables

```hcl
# versions.tf
terraform {
  required_version = ">= 1.6"
  required_providers {
    aws    = { source = "hashicorp/aws",    version = "~> 5.0" }
    google = { source = "hashicorp/google", version = "~> 5.0" }
  }
}

provider "aws"    { region = var.aws_region }
provider "google" {
  project = var.gcp_project
  region  = var.gcp_region
}
```

```hcl
# variables.tf
variable "aws_region"    { default = "us-east-1" }
variable "gcp_region"    { default = "us-central1" }
variable "gcp_project"   { type = string }
variable "aws_vpc_cidr"  { default = "10.10.0.0/16" }
variable "gcp_vpc_cidr"  { default = "10.20.0.0/16" }

# Private ASNs; any 16-bit value in 64512-65534 works
variable "aws_bgp_asn" { default = 65001 }
variable "gcp_bgp_asn" { default = 65002 }
```

### 2c. AWS side — VPC, Customer Gateways, VPN Connections

AWS Site-to-Site VPN requires a **Customer Gateway** per peer
IP and a **VPN Connection** per gateway pair. Because GCP HA VPN
exposes two external IPs, we need two Customer Gateways and two
VPN Connections ([AWS Site-to-Site VPN components](https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html)).

```hcl
# aws.tf
resource "aws_vpc" "this" {
  cidr_block           = var.aws_vpc_cidr
  enable_dns_hostnames = true
  tags = { Name = "mc-aws" }
}

resource "aws_vpn_gateway" "this" {
  vpc_id          = aws_vpc.this.id
  amazon_side_asn = var.aws_bgp_asn
  tags = { Name = "mc-aws-vgw" }
}

# One Customer Gateway per GCP HA VPN external IP
resource "aws_customer_gateway" "gcp" {
  for_each   = { for i, ip in google_compute_ha_vpn_gateway.gcp.vpn_interfaces : i => ip.ip_address }
  bgp_asn    = var.gcp_bgp_asn
  ip_address = each.value
  type       = "ipsec.1"
  tags       = { Name = "mc-cgw-${each.key}" }
}

resource "aws_vpn_connection" "to_gcp" {
  for_each            = aws_customer_gateway.gcp
  vpn_gateway_id      = aws_vpn_gateway.this.id
  customer_gateway_id = each.value.id
  type                = "ipsec.1"
  static_routes_only  = false  # BGP
  tags                = { Name = "mc-vpn-${each.key}" }
}

# Propagate learned BGP routes into the private route table
resource "aws_vpn_gateway_route_propagation" "priv" {
  vpn_gateway_id = aws_vpn_gateway.this.id
  route_table_id = aws_route_table.private.id
}
```

Important: `static_routes_only = false` turns on BGP; otherwise
the VPN tunnel is up but no prefixes are exchanged
([AWS VPN BGP docs](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html)).

### 2d. GCP side — HA VPN gateway, peer gateway, tunnels, BGP

GCP HA VPN requires four resources: the local HA VPN gateway,
an **External VPN Gateway** describing AWS, two **VPN Tunnels**
(one per AWS external IP), and a **Cloud Router** running BGP
([GCP HA VPN with AWS reference](https://cloud.google.com/network-connectivity/docs/vpn/how-to/creating-ha-vpn)).

```hcl
# gcp.tf
resource "google_compute_network" "this" {
  name                    = "mc-gcp"
  auto_create_subnetworks = false
}

resource "google_compute_subnetwork" "private" {
  name          = "mc-gcp-private"
  network       = google_compute_network.this.id
  region        = var.gcp_region
  ip_cidr_range = cidrsubnet(var.gcp_vpc_cidr, 8, 1)  # 10.20.1.0/24
}

resource "google_compute_ha_vpn_gateway" "gcp" {
  name    = "mc-gcp-havpn"
  region  = var.gcp_region
  network = google_compute_network.this.id
}

resource "google_compute_router" "gcp" {
  name    = "mc-gcp-router"
  region  = var.gcp_region
  network = google_compute_network.this.id
  bgp { asn = var.gcp_bgp_asn }
}

# Describe AWS as an external 4-interface peer (two AWS tunnels per AWS VPN, two VPNs)
resource "google_compute_external_vpn_gateway" "aws" {
  name            = "mc-aws-peer"
  redundancy_type = "FOUR_IPS_REDUNDANCY"
  dynamic "interface" {
    for_each = flatten([
      for v in aws_vpn_connection.to_gcp : [
        { id = 0, ip = v.tunnel1_address },
        { id = 1, ip = v.tunnel2_address },
      ]
    ])
    content {
      id         = interface.value.id
      ip_address = interface.value.ip
    }
  }
}

resource "google_compute_vpn_tunnel" "to_aws" {
  count                           = 4
  name                            = "mc-vpn-to-aws-${count.index}"
  region                          = var.gcp_region
  vpn_gateway                     = google_compute_ha_vpn_gateway.gcp.id
  vpn_gateway_interface           = count.index < 2 ? 0 : 1
  peer_external_gateway           = google_compute_external_vpn_gateway.aws.id
  peer_external_gateway_interface = count.index
  shared_secret                   = local.psk[count.index]
  router                          = google_compute_router.gcp.id
  ike_version                     = 2
}

# BGP peering — one interface + peer per tunnel
resource "google_compute_router_interface" "to_aws" {
  count      = 4
  name       = "mc-if-${count.index}"
  router     = google_compute_router.gcp.name
  region     = var.gcp_region
  ip_range   = local.bgp_ip_ranges[count.index]  # /30 inside 169.254.0.0/16
  vpn_tunnel = google_compute_vpn_tunnel.to_aws[count.index].name
}

resource "google_compute_router_peer" "to_aws" {
  count            = 4
  name             = "mc-peer-${count.index}"
  router           = google_compute_router.gcp.name
  region           = var.gcp_region
  peer_ip_address  = local.aws_bgp_ips[count.index]
  peer_asn         = var.aws_bgp_asn
  interface        = google_compute_router_interface.to_aws[count.index].name
  advertise_mode   = "DEFAULT"   # advertises subnets in the VPC
}
```

`local.psk`, `local.bgp_ip_ranges`, and `local.aws_bgp_ips` are
built from the AWS VPN Connection outputs
(`tunnel1_preshared_key`, `tunnel1_bgp_asn`,
`tunnel1_vgw_inside_address`, `tunnel1_cgw_inside_address`) so
both sides use exactly the parameters AWS generated.

### 2e. IKE/IPsec parameters

AWS generates defaults that are acceptable but broad. Narrow
them explicitly in the tunnel options so audit reports can show
an approved cipher set
([AWS VPN tunnel options](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html),
[GCP supported IKE ciphers](https://cloud.google.com/network-connectivity/docs/vpn/concepts/supported-ike-ciphers)):

| Parameter | Value | Rationale |
|---|---|---|
| IKE version | IKEv2 | Faster re-key; mandatory for HA VPN on GCP |
| Phase 1 encryption | AES-256-GCM-16 | GCM = authenticated encryption in one primitive |
| Phase 1 integrity | SHA2-256+ | SHA-1 is deprecated |
| Phase 1 DH group | 14, 15, 16, 19, 20, 21 | `≥ 14` for 2048-bit MODP or ECP |
| Phase 2 encryption | AES-256-GCM-16 | Same rationale |
| Phase 2 PFS group | 14+ | PFS on; no group 2 |
| Rekey margin | 270 s / 10% jitter | AWS defaults |

Set these on both tunnels of each `aws_vpn_connection` using
`tunnel1_ike_versions`, `tunnel1_phase1_*_algorithms`, etc.

### 2f. Routing and firewall posture

On AWS: enable VGW route propagation into the private route
tables (done above). Confirm the private tables show the GCP
CIDR as `vgw-...` / `propagated`.

On GCP: the Cloud Router advertises VPC subnets automatically
when `advertise_mode = "DEFAULT"`; verify in the Cloud Router
status that the `/24`s appear in **Advertised routes**.

Firewall:

- AWS Security Group on test instance: allow ICMP + SSH **from
  the GCP CIDR only** (`10.20.0.0/16`), not `0.0.0.0/0`.
- GCP Firewall rule: allow ICMP + SSH **from the AWS CIDR only**
  (`10.10.0.0/16`), direction `INGRESS`, applied via network
  tag `mc-test`.

### 2g. Secrets handling for the PSK

Pre-shared keys live in Terraform state. Two consequences:

1. Encrypt state at rest (S3 with SSE-KMS; GCS with CMEK) and
   restrict access ([Terraform remote state best practices](https://developer.hashicorp.com/terraform/language/state/remote)).
2. Never commit `terraform.tfstate`; never paste PSKs into a
   PR description or runbook. If you must rotate, rotate both
   sides atomically — a mismatched PSK gives "tunnel down" with
   no obvious diagnostic.

## 3. Validation steps

1. `terraform apply` is idempotent — a second apply reports
   `No changes`.
2. AWS console → VPC → Site-to-Site VPN Connections: both
   connections `Available`; each shows **2 tunnels Up**, status
   `UP`, BGP status `UP`, routes advertised and received both
   non-empty ([AWS VPN monitoring](https://docs.aws.amazon.com/vpn/latest/s2svpn/monitoring-overview.html)).
3. GCP console → Hybrid Connectivity → VPN → the HA VPN gateway:
   4 tunnels, each `Established`; Cloud Router → `BGP sessions`
   all `Established`; `Advertised routes` contains AWS CIDR,
   `Learned routes` contains GCP CIDRs
   ([GCP VPN monitoring](https://cloud.google.com/network-connectivity/docs/vpn/how-to/monitoring-vpn-tunnels)).
4. From an AWS private-subnet instance:
   `ping 10.20.1.X` (a GCP VM in `mc-gcp-private`) succeeds
   within one second.
5. From the GCP VM: `ping 10.10.1.X` succeeds.
6. `traceroute` from AWS shows a single hop into the GCP VPC
   (the tunnels are L3).
7. Fail one tunnel deliberately (set AWS tunnel 1 options to an
   incompatible cipher, apply, then revert): ping continues
   uninterrupted — BGP reconverges to the remaining tunnels in
   seconds. This is the test that proves redundancy, not just
   connectivity.
8. `terraform plan` on a clean clone of the repo against the
   existing deployment shows `No changes` — the configuration
   is the source of truth, not the console.

## 4. Rubric / review checklist

| # | Check | Weight |
|---|---|---|
| R1 | Non-overlapping CIDRs documented in `variables.tf` with explanatory comment | 10 |
| R2 | AWS VGW or TGW + two Customer Gateways + two VPN Connections created via Terraform (no console clicks) | 10 |
| R3 | GCP HA VPN gateway + External VPN Gateway (FOUR_IPS_REDUNDANCY) + four tunnels created via Terraform | 10 |
| R4 | BGP enabled on both sides (`static_routes_only = false`; Cloud Router with 4 peers); session established | 15 |
| R5 | IKEv2 + AES-256-GCM + SHA2-256+ + PFS DH group ≥ 14 on both tunnels; defaults overridden | 10 |
| R6 | VGW route propagation into AWS private route tables; GCP Cloud Router advertising VPC subnets | 10 |
| R7 | Security groups and firewall rules scoped to peer CIDR, not `0.0.0.0/0` | 5 |
| R8 | PSKs sourced from AWS VPN Connection outputs; Terraform state stored encrypted and access-controlled | 10 |
| R9 | Validation: AWS console shows 4/4 tunnel UP + BGP UP; GCP console shows 4/4 Established | 10 |
| R10 | Failover test: killing one tunnel does not interrupt end-to-end ping | 10 |

Pass threshold: **80/100**. R4 (BGP) and R10 (failover) are
must-haves — static-routed tunnels and single-tunnel topologies
pass the ping test and then collapse on the first real
maintenance event.

## 5. Common mistakes

1. **Overlapping CIDRs.** Both VPCs default to `10.0.0.0/16`.
   The VPN establishes, but packets to the peer CIDR are routed
   to the local VPC and dropped. Decide the address plan first.
2. **Static routes instead of BGP.** The tunnel is up, traffic
   flows, nobody notices until a subnet is added on one side —
   the other side never learns it. Dynamic routing is not
   optional for anything that will outlive the lab.
3. **Single tunnel.** Using `REDUNDANCY_TYPE = SINGLE_IP_INTERNALLY_REDUNDANT`
   on GCP paired to only one AWS Customer Gateway loses the SLA
   and takes a real outage on any maintenance event.
4. **PSKs in VCS.** Committing the generated PSK into a `.tfvars`
   file in a public repo is the classic footgun. Pull them from
   the AWS VPN Connection output into GCP tunnels via
   Terraform references; keep state encrypted.
5. **IKEv1 + SHA-1 + DH group 2.** AWS defaults include these
   for legacy compatibility; they fail internal audits. Pin
   IKEv2 + SHA-2 + DH ≥ 14 explicitly in tunnel options.
6. **Open security groups.** `0.0.0.0/0` on the AWS SG for test
   instances turns the private subnet into the internet.
   Scope to the peer CIDR.
7. **No MTU/MSS consideration for TCP.** IPsec adds overhead;
   TCP sessions over the VPN can hang on large payloads if PMTUD
   is blocked. AWS clamps MSS to 1379 on the VPN by default;
   verify this matches your workload if you see stalled flows
   ([AWS VPN MTU notes](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html)).
8. **Building this only to never use it.** VPN economics over
   public internet beat Direct Connect / Interconnect only up
   to a few TB/month. Record the expected cross-cloud volume
   now so the decision to migrate to dedicated interconnect
   has data behind it (see module SOLUTION Decision 4).

## 6. References

Primary (official project documentation):

- AWS Site-to-Site VPN User Guide —
  <https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html>
- AWS Site-to-Site VPN components —
  <https://docs.aws.amazon.com/vpn/latest/s2svpn/how_it_works.html>
- AWS VPN tunnel options and monitoring —
  <https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html>,
  <https://docs.aws.amazon.com/vpn/latest/s2svpn/monitoring-overview.html>
- GCP HA VPN overview —
  <https://cloud.google.com/network-connectivity/docs/vpn/concepts/overview>
- GCP HA VPN topologies —
  <https://cloud.google.com/network-connectivity/docs/vpn/concepts/topologies>
- GCP HA VPN to AWS reference —
  <https://cloud.google.com/network-connectivity/docs/vpn/how-to/creating-ha-vpn>
- GCP supported IKE ciphers —
  <https://cloud.google.com/network-connectivity/docs/vpn/concepts/supported-ike-ciphers>
- Terraform AWS provider (`aws_vpn_connection`) —
  <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpn_connection>
- Terraform Google provider (`google_compute_ha_vpn_gateway`) —
  <https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_ha_vpn_gateway>
- Terraform remote state best practices —
  <https://developer.hashicorp.com/terraform/language/state/remote>

Security and governance context:

- NIST AI Risk Management Framework — GOVERN 1.2 / MANAGE 4.1
  (control of the infrastructure plane) —
  <https://www.nist.gov/itl/ai-risk-management-framework>
- MITRE ATLAS — network-plane compromise is the pivot path
  this VPN must not provide to an attacker —
  <https://atlas.mitre.org/>
- OWASP Machine Learning Security Top 10 — ML06 (AI supply
  chain) depends on this network path being trustworthy —
  <https://owasp.org/www-project-machine-learning-security-top-10/>

Local context:

- Module rationale: `modules/mod-205-multi-cloud/SOLUTION.md`
  — in particular Decision 4 on dedicated interconnect vs.
  public-internet VPN.
- Downstream labs that depend on this VPN:
  [exercise-02](../exercise-02/SOLUTION.md) (deployment),
  [exercise-05](../exercise-05/SOLUTION.md) (DR drill).
