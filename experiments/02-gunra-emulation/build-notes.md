# Build notes

Running log for the Gunra build. Credentials, keys and passwords never go in here.

## Phases

| Phase | What | Status |
|---|---|---|
| 0 | Emulation plan from the advisory | Done |
| 1 | Build: Victim-02, Victim-01 additions, exec logging, FIM, pfSense to Wazuh | Done 2026-12-06 |
| 2 | Pre-flight sensor checks | Done, part of the runbook |
| 3 | Run 1, baseline, with ground-truth logging | Done 2026-12-06, 14:01 to 14:05 EST |
| 4 | Score Run 1, heatmap and Navigator layer | Done |
| 5 | Detections for the gaps, Sigma versions, logtest cases | Done 2026-12-06. False-positive pass still owed |
| 6 | Replay against the new rules | Run 2 done 2026-12-06, 19:17 to 19:20 EST. Tradecraft variations not done yet |
| 7 | Incident report for Run 2, reconciled with ground truth | Done |

## Source material

I read the advisory and broke its technique detail out by hand into topic notes (access, credentials, CVEs, encryption, escalation, files, Fortinet access, the full Initial Access to Impact tables, IPs, stealth, tools used). The emulation plan was built from those notes.

## Victim-02

- CT 103, hostname victim-02, 10.0.0.101/24 on vmbr1, gateway and DNS 10.0.0.1
- Ubuntu 22.04 LXC, unprivileged, nesting on (Proxmox default, left on for systemd)
- 1 core, 512 MB RAM, 512 MB swap, 8 GB disk
- Role: file server with synthetic patient records and fake backups

Accounts:
- **backupsvc:** sudo, long random password, stored in the Victim-01 vault
- **svc_legacy:** unused, forced password change set (`chage -d 0`), for T1098
- **support:** weak password from a common wordlist, no sudo, for the T1078.001 guessing test

Rule for this build: backupsvc and svc_legacy get passwords that aren't in any public wordlist. Checked with `grep -cx '<candidate>' rockyou.txt`. Otherwise a guessing run against Victim-02 would land on backupsvc directly and skip the whole vault chain.

Data:
- /srv/records: 200 patients of Synthea CSV output
- /srv/backups: three dated tarballs of /srv/records

Telemetry:
- Wazuh agent 4.9.2, pinned with `apt-mark hold`. The agent can't be newer than the manager
- Exec logging: auditd failed (issue 23), snoopy instead
- FIM realtime on /srv/records, /srv/backups, /etc/passwd, /etc/shadow, /etc/sudoers, /etc/group

Pre-flight checks passed:
- `touch /srv/records/fimtest2` fired rule 554 (file added, level 5) about a second later
- `ssh support@10.0.0.101 'id; /bin/true; uname -a'` from Kali logged every command with login, SSH source, uid, cwd and the full command line
- A failed SSH login as support from Kali was caught
- Test files removed, snapshot V02-Baseline taken

## Victim-01 additions

- CT 102, 10.0.0.100/24 on vmbr1, nesting on
- **Privileged container.** With nested Docker and AppArmor unconfined, root here is close to root on novacore. No impact steps ever run on Victim-01
- Snapshot V01-PreGunra taken before any changes

Exec logging is snoopy here too, not auditd. The kernel audit subsystem isn't namespaced, so auditd in a privileged container would register with the host kernel, receive events from the host and every other guest, and load its rules host-wide. That would mix Victim-02 and host activity into Victim-01's logs. Snoopy on both victims keeps the telemetry identical.

Built:
- **itadmin** account with sudo. Password set to the cracked Juice Shop admin password (scenario assumption)
- Confirmed the admin JWT from the SQLi login carries the admin's password hash in its payload, unsalted MD5. No 2FA on the admin
- Cracked it on Kali against rockyou with John: under a second on one CPU core. hashcat failed first because Kali had no OpenCL runtime
- **/opt/accessctl:** master.key (32 random bytes, hex, mode 600), config.ini pointing at the key and vault, vault.enc (AES-256-CBC, PBKDF2, salted) holding host, user and password for backupsvc on Victim-02. Directory mode 700, root only. Built with `read -s` so the password never touched the command line or history
- End to end: SSH to backupsvc on Victim-02 with the vault's password returned uid backupsvc in group sudo
- Snoopy confirmed over SSH
- FIM realtime on /opt/accessctl and the identity files
- rsyslog repeated-message reduction off on both victims (issue 25)
- Snapshots V01-Gunra-Baseline and V02-Baseline-2

Worth noting for the write-up: the admin password is in rockyou, so an SSH spray would land on itadmin without touching the web app at all. Two routes to the same account.

## pfSense to Wazuh

- pfSense remote logging to 10.0.0.10:514, Firewall Events, logging on for the LAN and WireGuard allow rules
- Default block logging off, to drop WAN-side home network noise (mDNS, SSDP, NetBIOS and so on)
- rsyslog on the Wazuh box converts the format and writes /var/log/pfsense.log, which the manager reads (issue 26)
- Confirmed: pings and a curl from Victim-02 to Kali showed up as `pf` decoded pass lines on interface vtnet1, rule "Default allow LAN to any"

Two limits to keep in mind:
- pf logs one line per new connection, the SYN that creates the state, with no byte count. Exfil shows up as a connection, not as an amount of data
- Decoded pass lines land on rule 87700, level 0. They don't reach the alerts index, so they aren't searchable in the dashboard without a custom rule or archives

The logs also include the Wazuh box's own traffic (DNS, feed updates). Any network rule needs to be scoped to the victims going to 10.100.0.0/24.

## Known lab gaps

- Victim-01 to Victim-02 traffic stays on vmbr1 and never crosses pfSense. Lateral movement leaves no network log.
- Commands run from a `pct enter` shell on the hypervisor aren't logged by snoopy, while every SSH command is. Anyone with console access to the hypervisor can act inside a container without leaving exec logs.
- Snoopy is userland. Root can turn it off.

## Issue log

Numbering continues from the [lab troubleshooting log](../../lab/troubleshooting.md).

### Issue 22: container on the WAN bridge with no IP

Victim-02 couldn't resolve anything. `ip a` showed no address and resolv.conf pointed at the home router. `pct config 103` showed net0 on vmbr0, the WAN-side bridge, with no IP set. If it had pulled DHCP there, it would have been on my home network outside pfSense.

Moved it to vmbr1 with a static IP, keeping the same MAC:
```
pct set 103 --net0 name=eth0,bridge=vmbr1,ip=10.0.0.101/24,gw=10.0.0.1,firewall=1,hwaddr=<same MAC> --nameserver 10.0.0.1
```
Now I run `pct config <id>` and check the bridge before first start on every new container.

### Issue 23: auditd won't start in an unprivileged LXC

`systemctl start auditd` exited 1 and looped on restart. Expected: the audit subsystem isn't namespaced, so an unprivileged container can't register as the audit daemon. That's also why Victim-02 is unprivileged. It shares the hypervisor's kernel and it's the box the encryptor runs on.

Purged auditd, installed snoopy. Wazuh has no snoopy decoder, which makes it the first piece of new detection content for this project.

### Issue 24: both agents stuck disconnected after a manager restart

A FIM test produced nothing. The agent log said "Process locked due to agent is offline", and `agent_control -l` showed both agents disconnected even though the manager had been up for minutes, ports 1514 and 1515 were listening, and the keys matched.

During cold-boot recovery the manager went down before wazuh-db was ready. The agents retried, sent a key request while the manager was still down, and hung on it. When the manager came back they never retried.

Restarted the agent on both victims and they came back. The FIM test fired within a second. Checking `agent_control -l` after any manager restart is now part of pre-flight.

### Issue 25: rsyslog folding repeated snoopy lines

auth.log on Victim-01 showed `message repeated 3 times: [ ... lsb_release -c -s]` instead of three lines. Ubuntu's rsyslog ships with `$RepeatedMsgReduction on`. For exec logging that hides how many times a command ran, and the folded line has a different shape, so a decoder for normal lines would miss it. Turned it off on both victims and took fresh snapshots.

### Issue 26: pfSense logs arriving but not decoding

wazuh-logtest took `filterlog[42941]:` as the hostname and nothing decoded. pfSense's BSD format sends no hostname field, so every field shifted left and the built-in pf decoder never matched. With a hostname inserted by hand, the same line decoded as `pf` and matched rule 87700.

RFC 5424 doesn't pre-decode in Wazuh either. So: pfSense on RFC 5424, the manager's syslog listener removed to free UDP 514, rsyslog on the Wazuh box rewriting each line into the classic format and writing /var/log/pfsense.log, and a localfile entry for it on the manager. The config is in [config/](config/).

Side note: for ICMP the pf decoder puts the ICMP id into dstport and leaves srcport empty. Rules can't rely on port fields for ICMP.

### Issue 27: C2 and exfil silently dropped by Kali's own firewall

On the first attempt the tool pull was skipped and the beacon hung. Ping from Victim-01 to Kali worked, TCP to the listener ports timed out after about three seconds (filtered, not refused).

Worked through it: WireGuard handshake fresh, routes fine, pings to every hop fine, listeners bound on 0.0.0.0. Then `nft list ruleset` on Kali: ufw with INPUT policy drop. It allowed ICMP and established traffic and dropped new inbound TCP. So every TCP technique failed while ping made the host look reachable.

`ufw allow from 10.0.0.0/24` and `ufw allow from 10.100.0.0/24`. Scoped to the subnets so passive FTP data ports work without opening Kali to everything.

The beacon also used a raw connect with no timeout, so one dropped SYN blocked the whole pivot. Each beacon is now wrapped in `timeout 3` and the tool pull has a 5 second limit.

Both containers were rolled back to clean snapshots before the measured run, since the failed attempt had already gotten partway through.

### Issue 28: decoder rejected a bare `<pcre2>` element and took the manager down

After installing local_decoder.xml, wazuh-logtest returned "Invalid element 'pcre2' for decoder" and the manager wouldn't start (analysisd CRITICAL 1202, configuration error in local_decoder.xml).

A bare `<pcre2>` element isn't valid inside a decoder. Wazuh takes a PCRE2 pattern as `<regex type="pcre2">`. Changed both snoopy child decoders, same pattern and order, re-copied, fixed ownership and permissions, restarted. This is the mirror of issue 12, where pcre2 was wrongly put in a rule. Rule of thumb now: decoders use `<regex type="pcre2">`, rules never take pcre2.

### Issue 29: reserved fields can't be matched with `<field name>` in rules

With the decoder fixed, the manager still refused the rules: "Failure to read rule 100020. Field 'action' is static", then the same for 100021 and `url`.

Wazuh reserves some decoded field names (srcip, dstip, srcport, dstport, protocol, action, url, id, status, srcuser, dstuser and others) and they're matched with their own tags. `<field name="action">` became `<action>pass</action>` and `<field name="url">` became `<url>`. The manager then loaded. Custom fields that aren't reserved, like command, cwd and login, stay as `<field name>`.

What I got wrong at the time: I treated `auth_present` as a custom decoded field too. It isn't decoded at all. It's text in the nginx line, which is why 100005 matches it with `<match>` and why 100021, written with `<field name="auth_present">`, never fired in Run 2.

### Notes

- **Rootcheck burst.** Every agent restart produces a burst of rule 510 (level 7). Exclude that window when scoring.
- **FIM compliance tags.** Rule 554 maps to HIPAA 164.312(c)(1) and (c)(2), PCI DSS 11.5 and NIST 800-53 SI.7. The encryption and backup deletion show up as HIPAA integrity events.
- **Snoopy format.** `snoopy[pid]: [login:... ssh:(src port dst port) sid:... tty:... uid:... cwd:...]: <command>`. The agent's own rootcheck commands come from cwd /var/ossec with no ssh field. Every SSH login also triggers a root-run MOTD command with no ssh field. Both need filtering.
- **WireGuard idle drop.** The first packet after the tunnel goes idle can drop until it re-handshakes. Keepalive is 25 seconds.
- **Phone paste.** Pasting a one-line install command from a phone split it into three lines and apt ran with no package. Exporting the variables first fixed it.

## Session log, 2026-12-06

- Started the build around 08:45 EST. Victim-02 from scratch, Victim-01 additions, snoopy on both, FIM, and the pfSense feed.
- Build and troubleshooting ran into the early afternoon. Issues 22 through 27.
- First attempt at the pivot hung on Kali's firewall. Fixed and rolled back.
- 14:01:46 to 14:05:23 EST: clean Run 1, start to finish. Under four minutes. The build took most of the day, which is about right for detection work. The instrumentation is the work. The attack is quick.
- Scored the same afternoon.
