# The lab

## Hardware

- Absolute Computers A7640, Intel i5, 19V 4.74A power supply
- Proxmox VE, node name novacore

One small host runs everything, so resources are tight. The Wazuh indexer is the bottleneck, especially on a cold boot.

## Network

All routing, inspection and remote access go through a virtualized pfSense firewall.

| Segment | Range | Notes |
|---|---|---|
| WAN | 192.168.61.0/24 | Home network side. pfSense WAN by DHCP |
| Lab LAN | 10.0.0.0/24 | Internal bridge vmbr1. No direct WAN access |
| WireGuard | 10.100.0.0/24 | Remote access into the lab |

| Host | Address | Role |
|---|---|---|
| pfSense | 10.0.0.1 | Gateway, DNS (Unbound), firewall logging to Wazuh |
| Wazuh | 10.0.0.10 | SIEM. Dashboard reachable over WireGuard only |
| Victim-01 | 10.0.0.100 | Web app host (nginx + Juice Shop in Docker) |
| Victim-02 | 10.0.0.101 | File server with synthetic records |
| Kali | 10.100.0.2 | Attacker, WireGuard peer |

Lab management and the Wazuh dashboard are reached through the WireGuard tunnel.

Anything that moves between Victim-01 and Victim-02 stays on vmbr1 and never touches pfSense, so host-to-host traffic inside the lab leaves no firewall log. Traffic to or from Kali crosses pfSense and does.

## Victims

**Victim-01** (CT 102). Ubuntu 22.04 LXC, privileged, nesting on. Docker runs inside it, and Juice Shop needed `--security-opt apparmor=unconfined` to start. Root in this container is close to root on the host, so nothing destructive ever runs here. nginx sits in front of Juice Shop so web traffic is logged in one consistent format, with a one-bit `auth_present` field that records whether an Authorization header was sent without logging the token itself.

**Victim-02** (CT 103). Ubuntu 22.04 LXC, unprivileged on purpose, 1 core, 512 MB RAM. Holds 200 synthetic patients generated with Synthea in /srv/records and three dated backup tarballs in /srv/backups. This is the only box the encryptor is allowed to touch.

## Telemetry

| Source | Victim-01 | Victim-02 |
|---|---|---|
| Wazuh agent 4.9.2 | yes | yes |
| auth.log / journald (sshd, sudo, PAM) | yes | yes |
| Exec logging (snoopy) | yes | yes |
| FIM, realtime | /opt/accessctl, /etc/passwd, shadow, sudoers, group | /srv/records, /srv/backups, /etc/passwd, shadow, sudoers, group |
| nginx access and error logs | yes | n/a |
| Juice Shop Docker output | yes | n/a |
| pfSense filter log | via rsyslog on the Wazuh box | same |

Why snoopy and not auditd: the Linux audit subsystem isn't namespaced. auditd won't start in an unprivileged container, and in a privileged one it would register with the host kernel and pull in events from the host and every other guest. Snoopy works the same way on both victims, so results compare cleanly. The tradeoff is that snoopy is userland, and an attacker with root can turn it off.

Config excerpts are in [../experiments/02-gunra-emulation/config/](../experiments/02-gunra-emulation/config/).

## Cold boot

After a full restart:

1. **Wazuh.** If the dashboard says "server is not ready yet", the indexer timed out. Start it alone, check cluster health, then start the manager, filebeat and dashboard in that order. The indexer has a 300 second startup timeout drop-in for this.
2. **Agents.** Run `agent_control -l` on the manager. Restart any agent that hasn't come back within a couple of minutes. They can hang on a key request if the manager was down when they retried.
3. **Victim-01.** If nginx returns 502, Juice Shop isn't up. `docker start juiceshop`. It has a restart policy now, so this should be rare.
4. **Kali.** Bring up wg0 and ping 10.0.0.1 to kick the handshake.
5. **Before any run:** a test request from Kali shows up in Wazuh, and a `touch` in a watched directory fires FIM on each victim.

## Troubleshooting log

Everything that broke while building the lab, and how it got fixed: [troubleshooting.md](troubleshooting.md).
