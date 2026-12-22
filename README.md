# Enterprise Azure Secure Platform — hub/spoke foundation

![Secure Azure Hub & Spoke — reference architecture](docs/engineering-architecture.svg)

[Engineering design notes](docs/engineering-notes.md) · [Repository files](https://github.com/yeshpal-devops/enterprise-azure-secure-platform)

**Portfolio reference lab · standalone repository · sandbox only**

This isolated Terraform lab models a dedicated hub and workload spoke, bidirectional peering, scoped inbound HTTPS, disabled implicit outbound access, and centralized Log Analytics. The earlier [private storage example](https://github.com/yeshpal-devops/azure-private-storage-foundation) complements this design; it is not automatically deployed here. No live cloud deployment is claimed.

```mermaid
flowchart LR
 H[Hub VNet / shared-services subnet] -->|VNet peering| S[Spoke VNet / workload subnet]
 S --> N[NSG: HTTPS from hub only]
 S -. future diagnostics .-> L[Log Analytics]
```

## Validate / plan

Use Terraform >= 1.7, AzureRM 4.57.x, a sandbox subscription and an approved region. The mocked test does not require cloud credentials, but provider download does.

```bash
terraform init -backend=false
terraform fmt -check -recursive
terraform validate
terraform test
terraform plan -var 'subscription_id=YOUR_SANDBOX_UUID'
```

The final plan requires approved Azure credentials and a registered provider. Do not apply in production. Log Analytics and connected services can incur charges; review the plan and cost before any sandbox deployment. State is local for this lab; bootstrap a protected remote state backend before team use.

## Design limits

No Azure Firewall, UDR egress routing, gateway transit, AKS, Azure Policy, DNS forwarding, virtual machines or diagnostic sources are deployed. Peering is not transitive; NSG rules are not a substitute for central egress controls. Next: protected state, firewall/routing, shared DNS, private endpoints, workload identities, diagnostic settings and threat-model/restore drills.

## Engineering scope

**Problem addressed:** Hub/spoke networking with security controls.

**Technical flow:** Hub ↔ spoke VNet peering → scoped NSG → Log Analytics workspace.

**Verification target:** Mock tests check both peering directions, default outbound and scoped ingress.

## Repository layout

- `docs/engineering-architecture.svg` — architecture visual.
- `docs/engineering-notes.md` — design, boundaries and verification.
- `main.tf`
- `tests/network.tftest.hcl`
- `.github/workflows/verify.yml` — validation-only CI, no cloud credentials or deployment.
- `SECURITY.md` — safe use and reporting guidance.

## Reproduce the checks

From the repository root:

```bash
terraform init -backend=false
terraform fmt -check -recursive
terraform validate
terraform test
```

The CI workflow is intended to run the same validation on pushes and pull requests. A configured workflow is not evidence of a successful run. See the Actions tab for actual results. These files are portfolio lab material, not a claim of customer delivery, certification, or production experience.
