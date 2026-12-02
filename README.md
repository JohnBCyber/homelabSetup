# homelabSetup

Reference copies of home lab and test environment projects for security testing, snapshotted 2026-12-02. None of this is my work. Each project lives on its own branch with the full upstream history of its default branch and its original LICENSE file. Upstream tags and release downloads are not included.

Get one with: `git clone -b GOAD --single-branch https://github.com/JohnBCyber/homelabSetup GOAD`

## Active Directory and Entra ID labs

| Branch | Upstream | License | What it is for |
|---|---|---|---|
| GOAD | https://github.com/Orange-Cyberdefense/GOAD | GPL 3.0 | Multi domain vulnerable AD lab for pentest practice |
| vulnerable-AD | https://github.com/safebuffer/vulnerable-AD | MIT | Script that makes an existing AD vulnerable to common attacks |
| BadBlood | https://github.com/davidprowe/BadBlood | GPL 3.0 | Fills a domain with realistic users, groups and bad ACLs |
| EntraGoat | https://github.com/Semperis/EntraGoat | MIT | Deliberately vulnerable Entra ID tenant scenarios |
| PurpleCloud | https://github.com/iknowjason/PurpleCloud | MIT | Terraform generator for Azure and Entra ID labs |
| SimuLand | https://github.com/Azure/SimuLand | MIT | Microsoft lab guides for hybrid identity attacks and detections (archived upstream) |
| MS-Attack-Range | https://github.com/oloruntolaallbert/MS-Attack-Range | MIT | Instrumented Azure lab with Sentinel for attack and detect work |
| AzureAD-Attack-Defense | https://github.com/Cloud-Architekt/AzureAD-Attack-Defense | MIT | Entra ID attack scenarios with matching detections and mitigations |
| DetectionLab | https://github.com/clong/DetectionLab | MIT | AD domain prebuilt with Splunk, Sysmon, osquery and Zeek (unmaintained upstream) |
| ludus | https://github.com/badsectorlabs/ludus | AGPL 3.0 | Proxmox based range builder; deploys AD labs from config |
| AutomatedLab | https://github.com/AutomatedLab/AutomatedLab | MIT | PowerShell framework to deploy Windows and AD labs on Hyper-V or Azure |
| MSLab | https://github.com/microsoft/MSLab | MIT | Microsoft scripts for fast Windows Server and AD labs on Hyper-V |
| CloudLabsAD | https://github.com/chvancooten/CloudLabsAD | MIT | Terraform and Ansible AD lab in Azure |
| ADLab | https://github.com/xbufu/ADLab | MIT | PowerShell module to build a practice AD forest |
| Invoke-ADLabDeployer | https://github.com/outflanknl/Invoke-ADLabDeployer | BSD 3 | Automated Windows and AD test networks on Hyper-V |
| Lab4PurpleSec | https://github.com/0xMR007/Lab4PurpleSec | MIT | Purple team homelab: vulnerable AD plus SIEM and detection stack |
| DO-LAB | https://github.com/DefensiveOrigins/DO-LAB | GPL 3.0 | Azure deployed AD lab with Sentinel from Defensive Origins |
| APT-Lab-Terraform | https://github.com/DefensiveOrigins/APT-Lab-Terraform | GPL 3.0 | Purple team attack and hunt lab in Terraform |
| red_team_attack_lab | https://github.com/Marshall-Hallenbeck/red_team_attack_lab | GPL 3.0 | Vagrant and Ansible lab for testing red team techniques |

## Cloud and container labs

| Branch | Upstream | License | What it is for |
|---|---|---|---|
| Clouds-Against-Humanity | https://github.com/ChiefGyk3D/Clouds-Against-Humanity | Apache 2.0 | Cloud security homelab teaching Zero Trust, DevSecOps and IaC |
| AWSGoat | https://github.com/ine-labs/AWSGoat | MIT | Deliberately vulnerable AWS infrastructure |
| iam-vulnerable | https://github.com/BishopFox/iam-vulnerable | MIT | Terraform for AWS IAM privilege escalation practice |
| kubernetes-goat | https://github.com/madhuakula/kubernetes-goat | MIT | Deliberately vulnerable Kubernetes cluster |

## Detection, SIEM and adversary emulation

| Branch | Upstream | License | What it is for |
|---|---|---|---|
| siem-docker-stack | https://github.com/ChiefGyk3D/siem-docker-stack | GPL 2.0 | Dockerized SIEM and SOC stack (OpenSearch, Logstash, Grafana, Wazuh) |
| pfsense-siem-stack | https://github.com/ChiefGyk3D/pfsense-siem-stack | MPL 2.0 | pfSense deployment, monitoring and security knowledge base |
| wazuh-docker | https://github.com/wazuh/wazuh-docker | GPL 2.0 | Official Wazuh SIEM and XDR Docker deployment |
| securityonion | https://github.com/Security-Onion-Solutions/securityonion | Elastic License 2.0 (source available; no offering it as a hosted service) | Network and host monitoring platform |
| attack_range | https://github.com/splunk/attack_range | Apache 2.0 | Builds instrumented environments to simulate attacks into Splunk |
| caldera | https://github.com/mitre/caldera | Apache 2.0 | MITRE automated adversary emulation platform |
| atomic-red-team | https://github.com/redcanaryco/atomic-red-team | MIT | Small ATT&CK mapped tests for validating detections |
| APTSimulator | https://github.com/NextronSystems/APTSimulator | MIT | Windows batch script that leaves APT style artifacts |
| Blacksmith | https://github.com/OTRF/Blacksmith | GPL 3.0 | Templates to build small research networks in Azure and AWS |

## Vulnerable targets

| Branch | Upstream | License | What it is for |
|---|---|---|---|
| vulhub | https://github.com/vulhub/vulhub | MIT | Docker Compose environments for hundreds of known CVEs |
| juice-shop | https://github.com/juice-shop/juice-shop | MIT | OWASP insecure web app |
| DVWA | https://github.com/digininja/DVWA | GPL 3.0 | Damn Vulnerable Web Application |
| WebGoat | https://github.com/WebGoat/WebGoat | GPL 2.0 or later | OWASP insecure Java app with lessons |
| crAPI | https://github.com/OWASP/crAPI | Apache 2.0 | OWASP vulnerable API |
| metasploitable3 | https://github.com/rapid7/metasploitable3 | BSD 3 style | Vulnerable Windows and Linux VMs |

## Infrastructure

| Branch | Upstream | License | What it is for |
|---|---|---|---|
| proxmox-templates | https://github.com/ChiefGyk3D/proxmox-templates | MIT | Proxmox VM and LXC templates for the lab |
