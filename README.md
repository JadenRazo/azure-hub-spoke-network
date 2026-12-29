# Azure Hub-and-Spoke Network

> **Status: archived reference.** This repository is an infrastructure design exercise, not a currently deployed or supported environment. It has no verified live deployment, benchmark results, screenshots, or production operating history.

Terraform for a three-VNet Azure lab: one hub, one workload spoke, and one DMZ spoke. The configuration explores centralized routing, network segmentation, private DNS, Azure Firewall, Bastion, and network telemetry.

[![Archived Azure design: a hub network with Bastion, Firewall, a shared services subnet and a reserved gateway subnet, peered with a workload spoke on the left and a DMZ spoke on the right. Route tables in both spokes point to the firewall. Private DNS, flow logs, storage and Log Analytics sit below.](https://cdn.jsdelivr.net/gh/JadenRazo/azure-hub-spoke-network@8ca206ff17d6d05f28dd2267f22c07ca0f9213c1/docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

The picture shows the code with its default values, not a running environment.

## What is implemented

- Three resource groups and VNets with non-overlapping address spaces
- Hub subnets reserved for Azure Firewall, Bastion, a future gateway, and shared services
- Workload web, application, and data subnets with separate NSGs
- DMZ public and reserved WAF subnets with separate NSGs
- Bidirectional hub-to-spoke VNet peerings; there is no direct spoke-to-spoke peering
- Optional Azure Firewall and Bastion resources
- Firewall-backed user-defined routes when the firewall is enabled
- Two private test VMs, one in each spoke
- A Private DNS zone linked to all three VNets
- Log Analytics, diagnostic settings, Network Watcher flow logs, and a storage account
- Example Azure Policy and NSG JSON files under `policies/`

The configuration is flat Terraform split by concern. It is not organized into reusable modules.

## What is not implemented

The repository does **not** contain:

- a VPN or ExpressRoute gateway (only a reserved `GatewaySubnet`)
- an Application Gateway or WAF (only a reserved `snet-waf` and related NSG rules)
- Terraform-managed Azure Policy definitions, assignments, or remediation tasks
- a remote-state bootstrap script; `terraform/backend.tf` contains only a commented example
- screenshots, KQL workbooks, or production evidence
- automated apply or destroy workflows
- evidence that the current provider/API combination has been applied successfully

Those boundaries matter: the code should be reviewed as a lab artifact, not as a production-ready Azure landing zone.

## How traffic would move

[![Four paths read from the rules: DMZ to workload is allowed, workload to DMZ is blocked by the DMZ subnet rules, spokes reach the internet through the firewall, and an administrator reaches a test VM through Bastion.](https://cdn.jsdelivr.net/gh/JadenRazo/azure-hub-spoke-network@8ca206ff17d6d05f28dd2267f22c07ca0f9213c1/docs/diagrams/traffic-paths.png)](docs/diagrams/traffic-paths.svg)

These paths are read from the route tables, the firewall policy and the NSG rules. Nobody has tested them in Azure.

1. **DMZ to workload.** The route table sends the packet to the firewall, a network rule allows it, and the web subnet's NSG accepts any source in `10.0.0.0/8`.
2. **Workload to DMZ.** The firewall allows it, but the NSG on `snet-public` accepts only the internet on ports 80 and 443 and the hub range. Azure Firewall [keeps the original private source address](https://learn.microsoft.com/en-us/azure/firewall/snat-private-range) for network rules, so the final deny rule should stop this traffic. Add an NSG rule for the workload range if you need this direction.
3. **Spoke to internet.** HTTP and HTTPS to any name, DNS and NTP leave through the firewall. There are no DNAT rules, so nothing is published inward.
4. **Administrator to a test VM.** Bastion reaches the VM over the peering, because the hub's own address range is a more specific route than the one that points to the firewall.

There is no peering between the two spokes. The peerings allow forwarded traffic. Hub peerings advertise gateway transit, but spoke peerings keep `use_remote_gateways = false` because no gateway resource exists.

## Review without creating resources

Terraform 1.7 or newer is required. These commands download the AzureRM provider but do not authenticate to Azure or change cloud resources:

```bash
cd terraform
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

Pull requests run the same static validation plus tfsec. CI deliberately has read-only repository permissions and receives no Azure credentials.

## Reproducing the lab

Deployment is intentionally manual because the configuration creates paid Azure resources and includes security choices that need environment-specific review.

1. Fork the repository and review every Terraform resource and NSG rule.
2. Create `terraform/terraform.tfvars` from the example. Keep it untracked and supply a unique, strong test-VM password through an appropriate secret workflow.
3. Configure an AzureRM backend yourself or explicitly accept local state for a disposable lab.
4. Authenticate with the least-privileged Azure identity suitable for your subscription.
5. Run `terraform plan` and inspect the complete plan, including estimated regional costs.
6. Apply only in a disposable subscription, then destroy and verify every resource is gone.

The included `scripts/deploy.sh` and `scripts/destroy.sh` are interactive convenience scripts. They can create or remove paid resources; neither is called by CI.

## Known limitations and risks

- Password authentication is enabled on both test VMs. A maintained design should use SSH keys or another passwordless access path.
- Several ingress and firewall rules are intentionally broad for a lab, including public HTTP/HTTPS rules and wildcard outbound web access. Narrow them to explicit sources, destinations, and services before reuse.
- The storage account and telemetry configuration need a fresh privacy, retention, networking, and regional-compliance review.
- The six NSG flow logs in `terraform/logging.tf` can no longer be created: [Azure stopped accepting new ones on June 30, 2025](https://learn.microsoft.com/en-us/azure/network-watcher/nsg-flow-logs-overview). Move them to virtual network flow logs before any apply.
- The firewall policy and the DMZ NSG disagree about workload to DMZ traffic, see [How traffic would move](#how-traffic-would-move).
- Provider schemas evolve; confirm current Azure support before planning.
- The sample policy JSON is not wired into Terraform and therefore enforces nothing.
- Disabling Azure Firewall removes the UDRs, so traffic behavior is materially different.
- There is no automated connectivity, failover, policy, restore, or destruction verification.
- Cost figures are omitted because Azure prices vary by region and change over time. Use the official Azure pricing calculator before any apply.

For an evidence-focused reading guide, see [WALKTHROUGH.md](WALKTHROUGH.md). Security reporting guidance is in [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
