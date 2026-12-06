# Detections

## Ruleset in place for Run 1

Custom rules carried over from Experiment 01, exported from the Wazuh dashboard: [run1-ruleset-export.csv](run1-ruleset-export.csv).

| ID | Level | What it catches |
|---|---|---|
| 100001 | 5 | sshd auth failure from a test address |
| 100002 | 12 | Nuclei scanner user agent in web logs |
| 100003 | 10 | Authenticated request to /ftp/ (auth_present=1) |
| 100004 | 9 | Sensitive file pulled from /ftp/ (.kdbx, .bak, .pyc, acquisitions.md) |
| 100005 | 8 | Authenticated request to /api/Users |
| 100006 | 5 | Web 5xx (feeds the burst rule) |
| 100007 | 10 | 5+ web 5xx from one source in 60 seconds |
| 100008 | 10 | Exception or SQL error in Juice Shop's Docker output |

Only 100005 fired during Run 1.

`auth_present` is a field I added to the nginx log format. It records whether an Authorization header was sent (1 or 0) without writing the token to disk.

## Being built for Run 2

In order of value for effort:

1. **sudo command content.** Rules on top of 5402 for commands that touch `/opt/accessctl`, `master.key`, `vault.enc`, `/etc/shadow`, `truncate` on `/var/log`, and `chpasswd`.
2. **Snoopy decoder.** Parse login, ssh source, uid, cwd and command. Drop the agent's own commands (cwd `/var/ossec`, no ssh field) and login MOTD noise. Then rules for find/ss discovery bursts, tar of data directories, and history tampering.
3. **Network.** A child of rule 87700 that alerts on any connection from 10.0.0.0/24 to 10.100.0.0/24. Doesn't use port fields for ICMP, because the built-in pf decoder puts the ICMP id there.
4. **Web path class.** Replace 100005 with a rule covering the sensitive API paths as a group, so /rest/user/authentication-details and its siblings are covered.
5. **Anti-forensics.** FIM on /var/log, alert on agent disconnect.
6. **Login bodies.** Body logging scoped to login endpoints, or a WAF, so the SQLi leaves a trace.

Every new rule gets a wazuh-logtest case from the Run 1 logs before it goes in, and a false-positive check against normal admin activity.
