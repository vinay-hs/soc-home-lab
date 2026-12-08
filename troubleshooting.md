# Troubleshooting

## 1. VMs could not reach each other
**Problem:** Kali was attached to "NAT", so it was isolated from other VMs.
**Cause:** With plain NAT, every VM gets its own private network.
**Fix:** Created a NAT Network `soclab` (10.0.2.0/24) and attached all VMs to it.
The "NAT Network" option only shows in VirtualBox **Expert** settings mode.

    VBoxManage natnetwork add --netname soclab --network "10.0.2.0/24" --enable --dhcp on

## 2. Kernel panic when booting the Ubuntu installer
**Problem:** `Kernel panic - not syncing: Fatal exception in interrupt`
**Fix:** In VM settings: 2 CPUs, enabled PAE/NX, enabled I/O APIC,
Paravirtualization Interface = Default.

## 3. Installer stuck at "Loading essential drivers"
**Fix:** Increased video memory from 16 MB to 128 MB (VMSVGA, 3D acceleration off).

## 4. Only half the disk used by default
**Fix:** Unticked "Set up this disk as an LVM group" in the installer,
so the root partition uses the full 50 GB (Wazuh stores a lot of log data).

## 5. Forgot the login username
**Cause:** German keyboard layout (QWERTZ) during install.
**Fix:** GRUB → Advanced options → recovery mode → root shell:

    mount -o remount,rw /
    ls /home          # shows the real username
    passwd <username> # reset password if needed

## 6. Low host RAM
**Problem:** 16 GB host with ~12 GB already used by Windows.
**Fix:** Wazuh VM 4 GB, Kali 2 GB, run only two VMs at a time,
used the `-i` flag on the Wazuh installer to skip the hardware check.


## 7. wazuh-manager / wazuh-indexer fail with "Result: timeout"
**Cause:** slow VM (4 GB RAM). The services need 2–5 min to start, but systemd gives up after ~90 s.
**Check:** `/var/ossec/logs/ossec.log` showed no errors, only a slow startup.
**Fix:** systemd override with a longer start limit, for each service:

```bash
sudo mkdir -p /etc/systemd/system/wazuh-manager.service.d
printf "[Service]\nTimeoutStartSec=600\n" | sudo tee /etc/systemd/system/wazuh-manager.service.d/override.conf
sudo systemctl daemon-reload
sudo systemctl restart wazuh-manager
```
(same for `wazuh-indexer`)

## 8. Dashboard login failed and "No API configuration found"
**Cause:** a host restart interrupted the installer before its last step
(applying the generated passwords and writing the API config for the dashboard).
The passwords in `wazuh-install-files.tar` were never applied.
**Fix:**
- Reset the admin password with `wazuh-passwords-tool.sh -u admin -p <new>`
- Tested the API user with `curl` → default credentials were still active
- Added the missing `hosts:` entry to `/usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml`
- Restarted `wazuh-dashboard` → API status Online

**To do:** change the default API password.

## 9. No copy-paste into the VMs
**Fix:**
- Ubuntu server: SSH through VirtualBox port forwarding (`ssh vini@localhost -p 2222`)
- Kali: Devices → Shared Clipboard → Bidirectional, then `VBoxClient --clipboard`


