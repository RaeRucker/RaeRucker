# Rae Rucker

Systems Analyst at a Microsoft partner. Most of my work is Azure backup and disaster recovery, Azure Policy, monitoring and patching. I also automate the checks I'd otherwise do by hand.

[LinkedIn](https://www.linkedin.com/in/raerucker/) · Email: `ruckerrae@gmail.com` · [Resume](https://drive.google.com/file/d/1wIsrEEz2DpDtINmuqP2pdbVwDIxHtdxW/view?usp=sharing)

---

## Projects

| Project | What it is |
|---|---|
| [azure-backup-daily-report](https://github.com/RaeRucker/azure-backup-daily-report) | Logic App that emails a daily Azure Backup health report covering failed jobs, vault settings, policy coverage, databases and storage growth |
| [azure-immutable-backup-vaults](https://github.com/RaeRucker/azure-immutable-backup-vaults) | Immutable Recovery Services vaults and tiered backup policies in Bicep, with Azure Policy auto-enroll that puts each tagged VM in the right vault and tier |
| [azure-site-recovery-failover-testing](https://github.com/RaeRucker/azure-site-recovery-failover-testing) | How I run Site Recovery test failovers, with a runbook, readiness check script and report template |
| [azure-vm-retirement-audit](https://github.com/RaeRucker/azure-vm-retirement-audit) | PowerShell script that finds VMs on retiring series and suggests what to move them to |
| [PowerShell-SQL-HealthCheck](https://github.com/RaeRucker/PowerShell-SQL-HealthCheck) | PowerShell health check for one or more SQL Server instances that builds an HTML report and can email it |
| [AKS-LogicMonitor-Monitoring](https://github.com/RaeRucker/AKS-LogicMonitor-Monitoring) | Getting AKS clusters into LogicMonitor with Helm, plus tuning to cut API load |
| [Security-Incident-Automation-with-Wazuh-Shuffle-and-TheHive](https://github.com/RaeRucker/Security-Incident-Automation-with-Wazuh-Shuffle-and-TheHive) | Home lab that sends Wazuh alerts from a Windows 10 machine through Shuffle into TheHive and emails an analyst |

---

## Work highlights

- Handle Azure escalations for 18+ client tenants through GDAP and B2B access
- Rebuilt a client's Azure backup to match its written backup policy: tiered policies, immutable geo-redundant vaults and Azure Policy that auto-enrolls tagged VMs
- Built a Logic App backup report that replaced 7+ hours of manual review a day and became the template for 10+ clients
- Run Azure Site Recovery test failovers and monthly HYCU restore tests, and write the DR runbooks and reports
- Audited client VMs for Azure series retirements and recommended an upgrade for each one
- Onboarded a production AKS cluster to LogicMonitor, cut its API calls and wrote the runbook
- Lowered client Azure spend by about 10% on average and built Turbo360 cost dashboards for every client we manage

---

## Tools I use

| Area | Tools |
|---|---|
| Cloud | Microsoft Azure, Azure Update Manager, Azure Arc |
| Scripting and automation | PowerShell, Logic Apps, ARM templates, Bicep (portfolio projects) |
| Identity and security | Entra ID, Conditional Access, Azure RBAC, managed identities, GDAP, Azure Policy, Defender for Endpoint |
| Monitoring | Azure Monitor, Log Analytics and KQL, Resource Graph, LogicMonitor |
| Backup and DR | Azure Backup, Azure Site Recovery, HYCU, MABS |
| Systems | Windows Server, Active Directory, DNS, SQL Server, Nutanix, Hyper-V, Exchange |
| DevOps | Git, GitHub Actions, Pester |

---

AZ-104 Azure Administrator · CompTIA Security+ · Microsoft Fundamentals certifications · Active Secret clearance · Army National Guard Staff Sergeant, deployed 2024
