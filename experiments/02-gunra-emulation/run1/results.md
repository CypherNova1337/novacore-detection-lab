# Run 1 results: baseline ruleset

- **Window:** 2026-12-06, 14:01:46 to 14:05:23 EST (19:01:46 to 19:05:23 UTC)
- **Ruleset:** what was already in place from Experiment 01. No new tuning for this run.
- **Evidence:** [groundtruth-kali.log](evidence/groundtruth-kali.log), [groundtruth-v1.log](evidence/groundtruth-v1.log), [run1-alerts.redacted.jsonl](evidence/run1-alerts.redacted.jsonl) (228 alerts), and the pfSense log for the window.

## How each step was scored

| Verdict | Meaning |
|---|---|
| **Detected** | An alert at level 7 or higher, or a custom rule, that names the hostile action |
| **Low-signal** | In the alerts index, but only as a level 3 "authentication success" or "Successful sudo to ROOT". The evidence is there if you go looking. Nothing flags it |
| **Logged, no alert** | Recorded and decoded, but it lands on a level 0 rule. Not in the alerts index and not searchable in the dashboard |
| **Invisible** | No trace in the alerts index |

## Step by step

| Time (UTC) | Technique | What happened | Verdict | Evidence |
|---|---|---|---|---|
| 19:01:47 | T1190 | SQLi login on Juice Shop, admin JWT returned | **Invisible** | Payload is in the POST body, which isn't logged. Clean URL, status 200 |
| 19:01:54 | T1539 / T1087 | Stolen token used on /api/Users | **Detected** | 100005, level 8 |
| 19:01:54 | T1087 | Stolen token used on /rest/user/authentication-details | **Invisible** | 100005 only matches /api/Users |
| 19:02:03 | T1078.003 / T1133 | SSH to itadmin on Victim-01 with the reused password | Low-signal | 5715, level 3 |
| 19:02:14 | T1548 | sudo to root | Low-signal | 5402, level 3 |
| 19:02:24 | T1555 / T1003 | Read the access-control key and decrypt the credential vault | Low-signal | 5402, level 3. The full command is in the alert: `cat /opt/accessctl/config.ini; openssl enc -d ... -in /opt/accessctl/vault.enc -pass file:/opt/accessctl/master.key` |
| 19:02:32 | T1083 / T1049 | find and ss on Victim-01 | **Invisible** | Not run through sudo. Snoopy captured it, but there's no decoder |
| 19:03:02 | T1136.001 | Created forticloud-sync with sudo | **Detected** | 5902 and 5901 (level 8), FIM 550 on passwd, shadow and group (level 7), 5555 |
| 19:03:13 | T1105 | scp the pivot tooling to Victim-01 | Low-signal | SSH sessions only |
| 19:03:23 | T1105 | apt install sshpass on Victim-01 | **Detected** | dpkg 2902 and 2904 (level 7), 5402 with the apt command |
| 19:04:14 | T1021.004 | SSH from Victim-01 to backupsvc on Victim-02 | Low-signal | 5715, level 3, internal source 10.0.0.100. No firewall log, the hop stays on vmbr1 |
| 19:04:15 | T1098 | Cleared svc_legacy's forced password change and set a new password | **Detected** | FIM 550 on /etc/shadow (level 7), 5555, 5402 with the command |
| 19:04:16 | T1003.008 | Read /etc/shadow on Victim-02 | Low-signal | 5402, level 3, command `head -5 /etc/shadow` |
| 19:04:16 | T1083 / T1049 | Discovery on Victim-02 | **Invisible** | Same as Victim-01 |
| 19:04:17 | T1105 | Pulled a tunneling stub from Kali:8000 | Logged, no alert | pfSense pass, rule 87700, level 0 |
| 19:04:17 | T1572 | Five beacons to Kali:2222 | Logged, no alert | pfSense pass x5, level 0 |
| 19:04:27 | T1005 / T1560 | Staged and archived /srv/records | **Invisible** | No sudo, no FIM on the staging path |
| 19:04:36 | T1048 | FTP upload to Kali:2121 | Logged, no alert | pfSense pass plus the passive data port, level 0 |
| 19:04:41 | T1567 | HTTP upload to Kali:8443 (stand-in for HTTPS) | Logged, no alert | pfSense pass, level 0 |
| 19:04:41 | T1490 | Deleted the three backups in /srv/backups | **Detected** | FIM 553 x3 (level 7), 5402 with the rm command |
| 19:04:42 | T1486 / T1657 | Encrypted /srv/records, dropped R3ADM3.txt | **Detected** | 5402 with the encryptor command, then a FIM storm: 19 x 554, 18 x 553, 60 x 550 |
| 19:04:53 | T1070.003 | Cleared shell history on Victim-02 | **Invisible** | `history -c` and `unset HISTFILE` are shell builtins. Nothing to log |
| 19:04:54 | T1685 | Truncated auth.log, syslog and wtmp on Victim-02 | Low-signal | 5402, level 3, full truncate command |
| 19:05:07 | T1070.003 | Cleared shell history on Victim-01 | **Invisible** | Same as Victim-02 |
| 19:05:08 | T1685 | Truncated auth.log, syslog and wtmp on Victim-01 | Low-signal | 5402, level 3, full truncate command |

## By technique

Scored against the 36-row [emulation plan](../emulation-plan.md):

| Verdict | Count | Techniques |
|---|---|---|
| Detected | 6 | T1136.001, T1098, T1539, T1490, T1486, T1657 |
| Low-signal | 8 | T1059.004, T1078.003, T1133, T1555, T1003, T1003.008, T1021.004, T1685 |
| Logged, no alert | 3 | T1572, T1048, T1567 |
| Invisible | 6 | T1190, T1083, T1049, T1005, T1560, T1070.003 |
| Mixed | 1 | T1105 (package install detected, tool pull at level 0, scp only as a login) |
| Not run this time | 6 | T1078.001, T1678, T1040, T1556.006, T1021.002, T1679 (built into the encryptor, not separately observable) |
| Out of scope | 6 | T1047, T1106, T1622, T1550.002/003, T1530, T1114 |

## What it means

**The SIEM caught what the attacker changed and missed what the attacker took.** Every detected step changed something on disk: a new account, a changed shadow file, a package, deleted backups, encrypted files. The steps that took things (the vault credentials, the shadow file, the records, the exfil) were low-signal, level 0, or invisible.

**The credential theft was in the alerts index the whole time.** sudo logs the full command line, and Wazuh keeps it in the alert. The vault decrypt, the shadow read and both log wipes are all sitting there as level 3 "Successful sudo to ROOT" with the exact command attached. Nobody would look, because the description is the same as every legitimate admin action. That makes it the cheapest fix in the whole run: a rule on top of 5402 that looks at the command for things like `vault.enc`, `master.key`, `/etc/shadow` and `truncate /var/log`.

**The log wipe didn't work.** Both truncate commands were logged by sudo before they ran, and every earlier line had already shipped to the manager. The full timeline survived centrally. A local wipe doesn't erase what the SIEM already holds. The wipe itself still raised nothing, because there's no FIM on /var/log and no rule on the command.

**The network told the whole exfil story at level 0.** The tool pull, the beacons and both uploads crossed pfSense and were decoded correctly. All of them landed on rule 87700 at level 0, so none of them reached the alerts index. One rule for "victim subnet to the VPN subnet" turns all four into alerts. pfSense logs one line per connection with no byte count, so even with that rule the theft shows as a connection, not as a volume of data.

**Passwords landed in the SIEM in plaintext.** The attacker set passwords for forticloud-sync and svc_legacy with `printf "user:password" | chpasswd` inside a sudo command, and sudo logged the whole line. Good for an investigator, bad for anyone who sets real passwords that way. Those two values are redacted in the published alerts.

**Snoopy captured everything and alerted on nothing.** Every command over SSH is in auth.log with the login, source IP, uid and working directory. Wazuh has no snoopy decoder, so none of it reaches a rule. Discovery and staging are only invisible because of that.

## Prediction check

The predictions were written into the emulation plan before the run. I predicted 20 rows as detected. Five of them were: the persistence account, the svc_legacy takeover, the backup deletion, the encryption and the ransom note. The token reuse was a sixth detection that I'd predicted as logged only. Most of the misses were steps I expected exec logging to catch, and exec logging was there but undecoded. The SQLi staying invisible was predicted.

## What gets built before Run 2

1. **Rule on 5402 command content.** Secret files, shadow reads, log truncation, chpasswd. Cheapest win.
2. **Snoopy decoder and rules.** find/ss discovery bursts, tar of data directories, reads of secret paths. Drop the agent's own commands (cwd /var/ossec, no ssh field) and the login MOTD noise.
3. **Network rule on 87700.** Alert on any connection from 10.0.0.0/24 to 10.100.0.0/24.
4. **Path-class web rule.** Replace the single-path /api/Users rule so sibling endpoints like /rest/user/authentication-details are covered.
5. **Anti-forensics.** FIM on /var/log and an alert on agent disconnect.
6. **The SQLi blind spot.** Request body logging on login-class endpoints, or a WAF in front.

What happened when these were built and the chain was replayed: [Run 2 results](../run2/results.md).
