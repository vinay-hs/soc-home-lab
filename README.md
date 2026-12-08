# SOC Home Lab

A virtual Security Operations Center (SOC) lab built to practise alert triage:
analysing security alerts and deciding whether they are true positives or false positives.

## Goal
Learn SOC analyst skills by building the environment myself, attacking it,
and investigating the alerts the SIEM produces.

## Architecture
```
Host: Windows laptop (16 GB RAM) running VirtualBox
 └── NAT Network "soclab" (10.0.2.0/24)
      ├── Ubuntu Server 26.04  → Wazuh SIEM 4.14 (manager, indexer, dashboard)
      ├── Kali Linux 2026.2    → attacker + monitored endpoint (Wazuh agent)
      └── Windows 11           → victim endpoint (Wazuh agent + Sysmon) [planned]
```

## Lab details
| VM | OS | IP | RAM | Role |
|---|---|---|---|---|
| wazuh-server | Ubuntu Server 26.04 | 10.0.2.3 | 4 GB | SIEM (Wazuh 4.14) |
| kali | Kali Linux 2026.2 | 10.0.2.5 | 2 GB | Attacker + monitored endpoint (agent 001) |
| windows-victim | Windows 11 | planned | 4 GB | Endpoint |

### Access from the host (VirtualBox port forwarding)
| Host port | Forwards to | Used for |
|---|---|---|
| 2222 | 10.0.2.3:22 | SSH into the Wazuh server |
| 8443 | 10.0.2.3:443 | Wazuh dashboard (https://localhost:8443) |

## Tools
| Tool | Purpose |
|---|---|
| VirtualBox | Virtualisation |
| Wazuh 4.14 | SIEM / XDR: log collection, detection rules, alerts |
| Sysmon | Detailed Windows event logging |
| Kali Linux | Attack simulation |
| Atomic Red Team | Attack techniques mapped to MITRE ATT&CK |

## Progress
- [x] Lab network (VirtualBox NAT Network)
- [x] Kali attacker VM
- [x] Ubuntu server VM
- [x] Wazuh installation (all-in-one: manager, indexer, dashboard)
- [x] Wazuh dashboard connected to the manager API
- [x] First agent: Kali Linux (agent 001)
- [x] Case 001: failed sudo → root access → new account (benign true positive)
- [ ] Case 002: SSH brute force from Kali
- [ ] Change default API passwords
- [ ] Windows endpoint + Wazuh agent + Sysmon
- [ ] Atomic Red Team simulations
- [ ] Custom detection rules

## Triage cases
| Case | Summary | MITRE ATT&CK | Verdict |
|---|---|---|---|
| [001](05-alert-triage/case-001-sudo-failed-then-useradd.md) | 3 failed sudo attempts, then root access and a new user account | T1110.001, T1548.003, T1136 | Benign true positive |

## Repository structure
| Folder | Content |
|---|---|
| `01-lab-setup` | VirtualBox, network and VM setup |
| `02-wazuh-install` | Wazuh all-in-one installation |
| `03-agents` | Agent installation (Kali, later Windows + Sysmon) |
| `04-attack-simulations` | Attacks run, with MITRE ATT&CK IDs |
| `05-alert-triage` | One investigation report per case |
| `06-detection-rules` | Custom Wazuh rules and tuning |
| `troubleshooting.md` | Problems I hit and how I fixed them |
