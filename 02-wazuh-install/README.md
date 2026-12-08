# Wazuh Installation

All-in-one install (manager, indexer, dashboard) of Wazuh 4.14.11 on Ubuntu Server 26.04.

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```
- `-a` all-in-one: manager, indexer and dashboard on one machine
- `-i` skip the hardware/OS check (VM has 4 GB RAM; Ubuntu 26.04 is not yet in the recommended list)

## Components
| Service | Role |
|---|---|
| wazuh-manager | receives agent logs, applies rules, creates alerts |
| wazuh-indexer | stores and searches alerts |
| wazuh-dashboard | web interface (https://localhost:8443 via port forwarding) |
| filebeat | ships alerts from the manager to the indexer |

## Health check
```bash
systemctl is-active wazuh-indexer wazuh-manager wazuh-dashboard
```
All three must return `active`.

## Issues during setup
- Services timed out on start (slow VM) → systemd `TimeoutStartSec=600` override
- Install interrupted by a host restart → generated passwords and dashboard API config were not applied; fixed manually

Details in [troubleshooting.md](../troubleshooting.md).

## Screenshots
### Wazuh dashboard connected to the manager API
![Wazuh API connection online](02-wazuh-install/dashboard-api-online.png)

