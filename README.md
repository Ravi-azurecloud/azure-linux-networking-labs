# Azure Networking & Linux Infrastructure Labs

Hands-on cloud infrastructure labs demonstrating secure virtual network segmentation, traffic filtering, and Linux server administration on Microsoft Azure.

## Architecture & Covered Scenarios
- **Virtual Network (VNet) & Subnetting:** Custom CIDR allocation separating public-facing jump/bastion tiers from private backend subnets.
- **Network Security Groups (NSGs):** Priority-based inbound/outbound security rules enforcing least-privilege port access (SSH/HTTP/HTTPS).
- **Routing & Peering:** Custom User-Defined Routes (UDRs) and VNet-to-VNet peering validation.
- **Linux Administration (Ubuntu):** SSH key-based authentication, `systemd` service lifecycle management, `journalctl` log analysis, disk/permission hardening, and socket/port diagnostics (`ss`, `curl`).

## Folder Structure
- `/vnet-nsg-architecture` – Subnet CIDR plans, NSG rule matrices, and traffic flow diagrams.
- `/linux-admin-scripts` – Bash health-check scripts and troubleshooting command references.
