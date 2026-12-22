# Secure Azure Hub & Spoke — engineering design

![Reference architecture](engineering-architecture.svg)

## Design and scope

The Terraform root models separate hub and spoke VNets with explicit peerings and scoped NSG ingress.

## Security boundaries

Implicit outbound access is disabled; no firewall, UDR, gateway transit or workloads are provisioned.

The workspace is created but diagnostic sources are not wired, so no actual log ingestion is implied.

## Verification and failure behavior

Mock tests verify declared peerings, outbound controls and rule configuration.

Review the README and CI results for reproducible commands. Do not present a passing static or mock test as evidence of production deployment or live control effectiveness.

## Production evolution

Add central firewall and routes, DNS, private endpoints, identity, diagnostic sources, backup and recovery drills.
