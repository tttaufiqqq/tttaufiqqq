## Cloud Projects (Azure)

| Project | Tech Stack | Description |
|---|---|---|
| [Laravel on AKS: Terraform + Argo CD](https://github.com/tttaufiqqq/ws2-azure-infra) | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![AKS](https://img.shields.io/badge/Azure_AKS-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![Application Gateway](https://img.shields.io/badge/App_Gateway_WAF-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure Firewall](https://img.shields.io/badge/Azure_Firewall-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Key Vault](https://img.shields.io/badge/Key_Vault-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) | <ul><li>Moved the [Animal Shelter](https://github.com/tttaufiqqq/Animal-Shelter-Workshop) Laravel app (5 databases on PostgreSQL, MySQL and MariaDB) from a homelab to AKS with layered Terraform, and Argo CD deploying from a separate [manifests repo](https://github.com/tttaufiqqq/argocd-azure-ws2)</li><li>No stored credentials: pods read Key Vault secrets and Blob Storage photos through Workload Identity, behind an Application Gateway WAF, Azure Firewall egress and private endpoints</li><li>89 recorded tests against the real subscription (88 pass), including a node reboot recovered in 285 s and a verified Azure Backup restore; 12 ADRs, destroyed after each of three builds</li></ul> |
| [Azure Identity & Access: Entra ID, PIM + Terraform](https://github.com/tttaufiqqq/azure-identity-access-infra-terraform) | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Entra ID](https://img.shields.io/badge/Entra_ID-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure RBAC](https://img.shields.io/badge/Azure_RBAC-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Key Vault](https://img.shields.io/badge/Key_Vault-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) | <ul><li>Least-privilege access in Terraform: Entra groups mapped to RBAC roles, Conditional Access, and a managed identity as the only reader of a Key Vault</li><li>Standing `Owner` removed with PIM (eligible, 4 hours, approval and MFA), with Activity Log alerts on role changes</li><li>Denial tests run as low-privilege users, a Conditional Access MFA policy enforced and observed in sign-in logs, and the environment destroyed and rebuilt from empty with no errors</li></ul> |
| [BuzzyHive on Azure: Container Apps + Terraform](https://github.com/tttaufiqqq/buzzyhive-azure-infra) | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Azure](https://img.shields.io/badge/Azure_Container_Apps-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL_Flexible_Server-4479A1?style=flat-square&logo=mysql&logoColor=white) ![IoT Hub](https://img.shields.io/badge/Azure_IoT_Hub-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure ML](https://img.shields.io/badge/Azure_ML-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) | <ul><li>Runs [BuzzyHive 2.0](https://github.com/tttaufiqqq/Kelulut-Hive-Harvest-Readiness-Prediction) (Laravel + React with a Flask KNN model) on Azure Container Apps, with Terraform split into three roots: remote state, governance and identity, and a destroyable lab</li><li>IoT Hub and a Function forward simulated device readings to Laravel, with predictions and Telegram alerts verified end to end; Azure ML trained and deployed the model</li><li>A k6 load test at 10 requests/s exposed MySQL deadlocks and probe restarts, found with Log Analytics; rebuilt from empty with `terraform plan` showing no changes, at a measured cost of US$1.53</li></ul> |
| [Azure Virtual WAN: Private Link + DNS](https://github.com/tttaufiqqq/azure-private-link-dns) | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Azure](https://img.shields.io/badge/Azure_Virtual_WAN-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure Firewall](https://img.shields.io/badge/Azure_Firewall-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![DNS Private Resolver](https://img.shields.io/badge/DNS_Private_Resolver-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Bastion](https://img.shields.io/badge/Azure_Bastion-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) | <ul><li>Reproduced and fixed a Private Link DNS failure in a secured Virtual WAN hub: a VM behind the firewall resolved a storage account to its public IP until a DNS Private Resolver hub extension made it resolve the private endpoint</li><li>Modular Terraform with NSG/ASG hardening, Azure Bastion, and an optional second region sharing one private DNS zone</li><li>Verified with a DNS test script and firewall DNS and rule logs queried with KQL; measured cost about US$34.54</li></ul> |
| [Cache-Aside Architecture on Azure](https://github.com/tttaufiqqq/azure-cache-aside-infra-architecture) | ![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure](https://img.shields.io/badge/Azure_App_Service-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Redis](https://img.shields.io/badge/Azure_Managed_Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) | <ul><li>Bicep implementation of the cache-aside pattern: App Service, Azure Managed Redis and PostgreSQL, plus a [Node.js API](https://github.com/tttaufiqqq/azure-cache-aside-app) for the read and write paths</li><li>Data traffic on private endpoints, with passwordless access to both data services through a user-assigned managed identity and Microsoft Entra ID</li><li>k6 load test: 2,876 requests, 0% failed, 94.46% cache hit rate, and a fallback to PostgreSQL when the cache fails</li></ul> |
| [Azure Administration Lab (AZ-104 Aligned)](https://github.com/tttaufiqqq/azure-az104-lab) | ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Entra ID](https://img.shields.io/badge/Entra_ID-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure Backup](https://img.shields.io/badge/Azure_Backup-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![App Service](https://img.shields.io/badge/App_Service-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![ARM](https://img.shields.io/badge/ARM_Templates-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) | <ul><li>One connected environment across six projects: Entra ID, RBAC with a custom role, VNet with a private-endpoint storage account, VM security, monitoring and App Service</li><li>Conditional Access with MFA, PIM with approval-based activation, and a completed access review</li><li>Azure Monitor alerts and KQL, a tested Azure Backup restore, and a Node.js [web app](https://github.com/tttaufiqqq/az104-webapp) with slot swaps, autoscale and backup</li></ul> |

### Azure Networking Highlights

Taken from each repo's Terraform/Bicep and its recorded test output or portal screenshots. Each "Evidence" line names what was observed; anything that was only defined in code is marked.

<details>
<summary><b>Laravel on AKS</b>: 1 VNet, 7 subnets, WAF in, firewall out, no public databases</summary>

| Subnet (VNet `10.20.0.0/16`) | Range | Purpose |
|---|---|---|
| `snet-aks` | `10.20.0.0/22` | AKS nodes (Azure CNI Overlay); default route sent to the firewall |
| `snet-postgres` / `snet-mysql` | `10.20.4.0/27` / `10.20.4.32/27` | Delegated to PostgreSQL and MySQL Flexible Server |
| `snet-vm` | `10.20.5.0/27` | MariaDB VM, NAT gateway for outbound |
| `snet-pe` | `10.20.5.32/27` | Private endpoints: Key Vault, Blob Storage, registry |
| `snet-appgw` | `10.20.6.0/24` | Application Gateway WAF_v2 |
| `AzureFirewallSubnet` | `10.20.7.0/26` | Azure Firewall Standard |

| Where | Direction | Rule |
|---|---|---|
| `nsg-vm` (MariaDB) | Inbound | Allow TCP 3306 from `10.20.0.0/22` (priority 100), deny all else (4000) |
| `nsg-appgw` | Inbound | Allow `GatewayManager` 65200-65535, `AzureLoadBalancer`, and TCP 80/443 from `Internet`; the WAF policy then blocks clients outside the allow-list |
| Firewall (AKS egress) | Outbound | `0.0.0.0/0` via the firewall; allowed only by FQDN (AKS tag, Azure control plane, `*.azurecr.io`, monitoring, Argo CD image hosts, `*.toyyibpay.com`) plus UDP 123 and `AzureCloud` 443/9000/1194 |

**Evidence:** route `0.0.0.0/0` to `10.20.7.4` (F2); `github.com`, `login.microsoftonline.com` and `dev.toyyibpay.com` reachable from a pod, while `example.com`, `www.bing.com` and `api.ipify.org` blocked (F3, F4), with the denials in the firewall log (F7). Pod resolves the databases to `10.20.4.4`, `10.20.4.36` and `10.20.5.4` and reaches ports 5432/3306 (N1). PostgreSQL and MySQL `publicNetworkAccess: Disabled` and the VM has no public IP (N2). Key Vault, Blob and registry names resolve to `10.20.5.36-39` (P2), and the app still read secrets after the AKS subnet was removed from their firewalls (P4). WAF in Prevention mode with OWASP 3.2 blocked SQL injection and XSS probes (E5, E7).
**Not separately tested:** the NSG's deny rule on its own. The AKS API server is public, restricted to the admin's IP and the firewall's.

</details>

<details>
<summary><b>BuzzyHive on Container Apps</b>: 3 subnets, each with an NSG</summary>

| Subnet (VNet `vnet-hive-lab`, `10.0.0.0/16`) | Range | Purpose |
|---|---|---|
| `snet-aca` | `10.0.0.0/23` | Container Apps environment (delegated to `Microsoft.App`) |
| `snet-pe` | `10.0.2.0/24` | Private endpoints: Key Vault, Storage |
| `snet-mysql` | `10.0.4.0/28` | MySQL Flexible Server (delegated), no public endpoint |

| NSG | Direction | Rule |
|---|---|---|
| `nsg-snet-aca` | Inbound | `allow-web-in`: TCP 80/443 from `Internet` |
| `nsg-snet-pe` | Inbound | `allow-aca-to-pe`: TCP 443 from `10.0.0.0/23` to `10.0.2.0/24`; `deny-other-in` (4000) |
| `nsg-snet-mysql` | Inbound | `allow-aca-to-mysql`: TCP 3306 from `10.0.0.0/23` |

Three private DNS zones are linked: Key Vault, Blob and MySQL. IoT Hub, the Function and Azure ML sit outside the VNet; the Function reaches Laravel over its public ingress, protected by an API key.
**Evidence:** portal screenshots of `nsg-snet-mysql` (one custom inbound rule from the apps subnet) and `nsg-snet-aca` (80/443 from the internet), plus the subnet and delegation view.
**Not separately tested:** the project's own log says the Container Apps NSG rule was not tested on its own (the site and Jobs worked with it in place).

</details>

<details>
<summary><b>Virtual WAN: Private Link + DNS</b>: hub-and-spoke, default-deny NSGs</summary>

| VNet | Range | Role |
|---|---|---|
| Virtual WAN hub (secured, Azure Firewall with DNS proxy `10.100.0.132`) | `10.100.0.0/23` | Routes and filters all spoke traffic |
| Workload | `10.1.0.0/16` (`10.1.0.0/24` client, `10.1.2.0/24` private endpoint) | Client VM and storage account with public access disabled |
| DNS extension | `10.200.0.0/16` (resolver `10.200.1.0/28`, inbound endpoint `10.200.1.4`) | DNS Private Resolver |
| Bastion (optional) | `10.201.0.0/16` (`10.201.0.0/26`) | SSH to the VM with no public IP |
| Region 2 (optional) | hub `10.101.0.0/23`, workload `10.11.0.0/16`, DNS `10.210.0.0/16` | Same pattern, shared private DNS zone |

| NSG | Direction | Rule |
|---|---|---|
| Workload subnet | Outbound | Allow 443 from the client ASG to the storage ASG (100); allow 53 to the firewall `/32` (110). No explicit deny rule; the default route goes through the firewall |
| Workload subnet | Inbound | Allow 22 from the Bastion subnet (120), only when Bastion is enabled |
| Private endpoint subnet | Inbound | Allow 443 from the client ASG to the storage ASG (100); deny all in and out (4096) |
| DNS extension | Inbound | Allow 53 from the hub prefix; deny all in and out |

**Evidence:** with the fix off, the storage account resolved to the public IP `20.60.104.1`; with it on, to the private endpoint `10.1.2.4`. Region 1's client resolved region 2's storage to `10.11.2.4`, but the connection failed, and the firewall log shows `Action = Deny` with "No rule matched" on port 443. The VNet's DNS server is the firewall (`10.100.0.132`), shown in the portal.

</details>

<details>
<summary><b>Cache-Aside on Azure</b>: VNet integration + private endpoints, public access off</summary>

| Subnet (VNet `10.20.0.0/16`) | Range | Purpose |
|---|---|---|
| `snet-app` | `10.20.1.0/24` | App Service VNet integration, delegated to `Microsoft.Web/serverFarms`, all outbound routed through the VNet |
| `snet-private-endpoints` | `10.20.2.0/24` | One private endpoint each for PostgreSQL and Redis |

Private DNS zones `privatelink.postgres.database.azure.com` and `privatelink.redis.azure.net` are linked to the VNet. PostgreSQL and Redis both have `publicNetworkAccess: Disabled`.
**No NSGs are defined in this project:** isolation comes from disabling public access, the private endpoints and the delegated subnet.
**Evidence:** the app, which can only run inside Azure, reached both services and served a 94.46% cache hit rate under the k6 test.

</details>

<details>
<summary><b>AZ-104 Lab</b>: portal-built VNet, NSG and private endpoint</summary>

| Item | Detail |
|---|---|
| VNet `vnet-lab` | `10.0.0.0/16`: `snet-resources` `10.0.1.0/24`, `snet-privateendpoints` `10.0.2.0/24` |
| `nsg-resources` | Inbound RDP allowed from my IP only; outbound allowed within the VNet; attached to `snet-resources` |
| Storage `stlablab` | Public access disabled, reached only through `pe-stlablab-blob` at `10.0.2.4`, with a linked private DNS zone |

**Evidence:** screenshots of the NSG inbound and outbound rules and the subnet association, and the DNS lookup resolving the storage name to a `10.0.2.x` address.

</details>

---

## System Projects

| Project | Tech Stack | Description |
|---|---|---|
| [BuzzyHive 2.0](https://github.com/tttaufiqqq/Kelulut-Hive-Harvest-Readiness-Prediction) | ![Laravel](https://img.shields.io/badge/Laravel_13-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black) ![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat-square&logo=inertia&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![cPanel](https://img.shields.io/badge/Exabytes_cPanel-FF6C2C?style=flat-square&logo=cpanel&logoColor=white) | <ul><li>Final Year Project: IoT + ML system for kelulut (stingless bee) harvest readiness monitoring</li><li>ESP32 sensors push live data, a KNN classifier predicts readiness, and Telegram alerts beekeepers</li><li>Deployed via a GitHub Actions CI/CD pipeline (lint, deploy, deploy-ml); live at buzzyhive.urban-alert.com</li></ul> |
| [Animal Shelter Workshop](https://github.com/tttaufiqqq/Animal-Shelter-Workshop) | ![Laravel](https://img.shields.io/badge/Laravel_11-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![Livewire](https://img.shields.io/badge/Livewire-4E56A6?style=flat-square&logo=livewire&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) | <ul><li>Animal rescue and adoption platform with 5 databases across 3 engines (PostgreSQL, MySQL, MariaDB) on a Tailscale VPN mesh</li><li>Cross-database relationships enforced at the application layer</li><li>BITU3923 Workshop II</li></ul> |


## DevOps Practice

| Project | Tech Stack | Description |
|---|---|---|
| [Homelab: End-to-End DevOps](https://github.com/tttaufiqqq/proxmox-homelab-taufiq/tree/main/docs/19-devops-practice) | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![Vault](https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white) | <ul><li>Self-directed DevOps pipeline run against a real 5-database Laravel app ([Animal Shelter Workshop](https://github.com/tttaufiqqq/Animal-Shelter-Workshop)) on a Proxmox homelab</li><li>Infrastructure as code with Terraform and Ansible (roles, Molecule tests, Vault-backed secrets), and a 2-node k3s cluster with ArgoCD GitOps that auto-reverts manual drift</li><li>Hardened CI/CD with pre-deploy backups and drift checks, plus Prometheus, Grafana, Loki and Alertmanager monitoring</li></ul> |

---

## Technical Skills

**Languages**

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Frameworks & Tools**

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat-square&logo=inertia&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Vault](https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

**Security & Testing**

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Ghidra](https://img.shields.io/badge/Ghidra-FF0000?style=flat-square&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-004170?style=flat-square&logoColor=white)
