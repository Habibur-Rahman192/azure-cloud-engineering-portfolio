\# Azure Cloud Engineering Portfolio



A hands-on portfolio documenting my 18-week programme to pass the \*\*Microsoft AZ-104 (Azure Administrator)\*\* exam and move from Service Desk Analyst to \*\*Cloud Engineer\*\*.



Every week combines a practical lab, a knowledge check, an incident-ticket troubleshooting exercise, and redacted evidence. The labs build towards one enterprise-style project, \*\*Northstar Office Services\*\*: a small-business Azure environment for roughly 15 staff (management, finance, general).



\## About



\- \*\*Background:\*\* Service Desk Analyst with around 2 years of IT support experience

\- \*\*Goal:\*\* Pass AZ-104 and become competitive for Cloud Engineer roles

\- \*\*Study pattern:\*\* Weekends only (Saturday lab session, optional Sunday review)

\- \*\*Timeline:\*\* 14 Nov 2026 to 13 Mar 2027, plus buffer weekends



\## Lab environment



| Item | Value |

| --- | --- |

| Region | UK South |

| Resource group | `rg-az104-lab-uksouth` |

| Primary VNet | `vnet-az104-lab` (10.10.0.0/16) |

| Peered VNet | `vnet-az104-peer` (10.20.0.0/16) |

| NSG | `nsg-az104-lab` |

| Tags | `Environment=Lab`, `Project=AZ104`, `Owner=Student`, `Purpose=Learning` |



Tooling is introduced gradually: Azure Portal first, then PowerShell and Azure CLI, then Bicep.



\## Progress



| Week | Topic | Status |

| --- | --- | --- |

| 1 | Foundation, subscriptions, cost management | Complete |

| 2 | Microsoft Entra ID and Azure RBAC | Complete |

| 3 | Governance, Policy, locks, cost management | Complete |

| 4 | Networking fundamentals, NSGs, DNS | Complete |

| 5 | Peering, routing, load balancing, network troubleshooting | Complete (\[Week-05](Week-05/)) |

| 6 | Storage accounts, Blob, redundancy | Not started |

| 7 | Storage security, Azure Files, data protection | Planned |

| 8 | Virtual machines, disks, OS | Planned |

| 9 | VM operations, availability, scaling, troubleshooting | Planned |

| 10 | ARM templates and Bicep | Planned |

| 11 | Containers, ACR, App Service | Planned |

| 12 | Azure Monitor, Log Analytics, alerts, KQL | Planned |

| 13 | Backup, restore, Site Recovery concepts | Planned |

| 14 | PowerShell, CLI, automation | Planned |

| 15 | Timed practice, objective mapping, gap closure | Planned |

| 16 | Integrated project: design and build | Planned |

| 17 | Project test, break-fix, documentation | Planned |

| 18 | Exam readiness, portfolio presentation, mock interviews | Planned |



Weeks are labelled either \*\*AZ-104 Exam Core\*\* or \*\*Cloud Engineering Career Extension\*\*. The exam remains the priority.



\## Highlights so far



\- \*\*Networking:\*\* Built two peered VNets with a custom route table and an internal Standard Load Balancer fronting two Linux VMs (no public IPs, SSH key authentication).

\- \*\*Troubleshooting:\*\* Diagnosed an NSG misconfiguration (rule allowed port 8080 instead of 80) using Network Watcher IP flow verify and NSG diagnostics. Diagnosed a load balancer failure caused by a wrong backend port.

\- \*\*Resilience testing:\*\* Verified load balancer failover by stopping a backend VM, then its service, and watching the health probe mark it unhealthy.

\- \*\*Cost control:\*\* Budget alerts, tagging, and full teardown after labs.



\## Weekly format



Each week folder contains:



1\. \*\*Objectives and architecture:\*\* what is being built and why

2\. \*\*Lab steps:\*\* Portal first, with CLI or PowerShell equivalents where relevant

3\. \*\*Evidence:\*\* redacted screenshots

4\. \*\*Incident ticket:\*\* Symptom, Investigation, Evidence, Root Cause, Resolution, Prevention

5\. \*\*Knowledge check:\*\* five questions, plus a Green/Amber/Red confidence rating

6\. \*\*Cleanup and cost review:\*\* resources removed, charges checked



\## Assessment checkpoints



\- Weekly five-question knowledge check

\- Midpoint assessment after Week 9

\- Timed practice in Week 15

\- Final assessment and mock interviews in Week 18

\- Exam readiness target: consistently 80% or higher across multiple timed assessments, with no major weak domain



\## Security and data handling



\- No passwords, keys, tokens, SAS URLs, tenant IDs, subscription IDs or personal information are committed

\- Screenshots are redacted before upload

\- All lab data is synthetic

\- RDP and SSH are never exposed broadly; lab VMs have no public IPs

\- VMs are deallocated and labs torn down after each session



\## Repository structure



```

azure-cloud-engineering-portfolio/

├── 00-README.md

├── Week-01/

├── Week-02/

├── ...

└── Week-05/

&#x20;   ├── README.md

&#x20;   └── screenshots/

```



New week folders are added as each week is completed.



\## Skills demonstrated



Azure subscriptions and cost management, Microsoft Entra ID, RBAC, VNets and subnets, NSGs, VNet peering, user-defined routes, internal load balancing, Network Watcher diagnostics, PowerShell (Az module), structured troubleshooting and technical documentation.





