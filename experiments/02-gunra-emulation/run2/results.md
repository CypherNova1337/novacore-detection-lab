# Run 2 results: tuned ruleset

- **Window:** 2026-12-06, 19:17:55 to 19:20:56 EST
- **Attack:** the same scripted chain as Run 1, unchanged. The scripts don't know the rules exist.
- **Ruleset:** Run 1's rules plus a snoopy decoder, six command rules, a network rule and a path-class web rule. All in [../detections/](../detections/).
- **Evidence:** [run2-alerts.redacted.jsonl](evidence/run2-alerts.redacted.jsonl) (245 alerts) and [run2-pf.log](evidence/run2-pf.log) (the pfSense log for the window)

Scored with the same four verdicts as [Run 1](../run1/results.md#how-each-step-was-scored).

## The swing

By plan row (the 24 rows of the [emulation plan](../emulation-plan.md) that the chain actually performs):

| Verdict | Run 1 | Run 2 |
|---|---|---|
| Detected | 6 | 21 |
| Low-signal | 8 | 2 |
| Logged, no alert | 3 | 0 |
| Invisible | 6 | 1 |
| Mixed | 1 | 0 |

The two still low-signal are the SSH logins (T1078.003, T1133). That's on purpose. Every login already lands at level 3, and turning all of them into alerts would bury the ones that matter. The one still invisible is the SQL injection login.

There's a per-technique [heatmap](../coverage/heatmap.html) and ATT&CK Navigator layers for [Run 1](../coverage/navigator-run1.json) and [Run 2](../coverage/navigator-run2.json) in [../coverage/](../coverage/).

## What fired

| Rule | Level | Rows | What it caught |
|---|---|---|---|
| 100011 credential access | 12 | 5 | The vault decrypt on Victim-01, the shadow read on Victim-02 |
| 100012 discovery | 6 | 5 | find, ss and last on Victim-01, find and ss on Victim-02 |
| 100013 log and history tampering | 12 | 10 | History clearing and log truncation on both hosts |
| 100014 account changes | 10 | 3 | The svc_legacy reset |
| 100015 staging | 8 | 2 | tar and gzip of /srv/records |
| 100016 transfer and exfil commands | 8 | 11 | The five raw-socket beacons, the FTP upload, the HTTP upload |
| 100020 records segment to VPN | 10 | 9 | Tool pull, five beacons, FTP control and data, HTTP upload |
| 100005 /api/Users | 8 | 1 | Stolen token on /api/Users |
| 100021 sensitive API class | 8 | **0** | Should have caught /rest/user/authentication-details. Didn't |

Everything Run 1 caught still fired: new user and group (5902, 5901), the FIM storm on the encryption and backup deletion (36 x 550, 21 x 553, 19 x 554), and the dpkg alerts for the sshpass install.

## Things the numbers hide

**Rows aren't actions.** 36 command-rule alerts came from about 20 actions. Snoopy logs the `bash -c` wrapper, the `sudo` line and, on the pivot host, the `ssh` command that carries the remote command, and the same string matches at each layer. 100013 fired 10 times for four actions. That needs collapsing before an analyst sees it.

**The forticloud-sync account wasn't caught by the new rule.** 100014 is anchored on `^useradd`, and the useradd ran inside `sudo sh -c '...'`, so the logged line starts with `sudo`. Snoopy didn't log useradd as its own line either. The account still alerted through the default rules (5902, 5901, FIM on passwd and shadow), so the technique stays detected, but the rule I wrote for it missed.

**Commands run under sudo only show up as the sudo line.** cat, openssl and useradd running as root never appeared as their own snoopy lines. The rules caught the vault decrypt and the log wipe because the whole command was in the `sudo sh -c` string. An attacker who gets a root shell and types commands one at a time is the next thing to test.

**The history clearing was caught because of how it was sent.** `history -c` and `unset HISTFILE` are shell builtins that never start a process. They showed up here because they were part of a `bash -c` string sent over SSH, and the `rm ~/.bash_history` in the same string matched. Typed into an interactive shell, the builtins would still be invisible.

**The network rule knows where the attacker is.** 100020 alerts on the victim subnet talking to the VPN subnet, which is where Kali lives. That's a lab rule, not a behavioral one. The pfSense log for this run shows Victim-01 pulling sshpass from the Ubuntu archive over plain HTTP at 19:19:39, and nothing alerted, because that destination is the internet. A real attacker's C2 and exfil would be on the internet too. The version that would work on a real network is an egress allowlist for the server segment: alert on anything outbound that isn't on the list.

**The pivot leaked its own secrets.** The pivot script passes backupsvc's password to Victim-01 over SSH stdin so it never lands in a command log. Then it runs `sshpass -p <password> ssh backupsvc@...`, which puts the password straight back on the command line. Snoopy logged it, and it ended up in the SIEM in plaintext, along with itadmin's password from the `echo ... | sudo -S` lines. Good for whoever investigates, bad practice for anyone scripting like this. Those values are redacted in the published alerts.

## Still missed

- **T1190, the SQL injection login.** Zero alerts in both runs. The payload is in a POST body nothing logs. This needs body logging on the login endpoint or a WAF. No Wazuh rule can fix it.
- **/rest/user/authentication-details.** 100021 never fired. Most likely cause: it matches `<field name="auth_present">`, but `auth_present` isn't a decoded field. It's text in the nginx line, and the working rule 100005 matches it with `<match>auth_present=1</match>`. The fix is to use the same `<match>` in 100021 and confirm with wazuh-logtest against a real log line from this run.

## What this run doesn't prove

The rules catch the technique. They aren't shown to be quiet. Run 2 was a replay on an idle lab with no normal activity beside it, so every alert in it is the attack.

Some of these will be noisy on a real system:
- **100011** matches `master`, `shadow` and `vault` anywhere in a command. `git checkout master` would fire it at level 12.
- **100012** fires on any find, ss or last. Admins run those all day.
- **100013** fires on any truncate.
- **100020** is scoped to a subnet only an attacker uses here.

Next is a false-positive pass: a window of normal admin work with no attack, scored for how often each rule fires. Then tighten, and replay with varied tradecraft (an interactive root shell, a different archiver, exfil to an internet address) to check the rules catch behavior and not my script's exact strings.

## Bottom line

Run 1 showed the attack mostly at the moment of impact. Run 2 shows it from the first credential read onward: discovery, lateral movement, staging, C2, both exfil channels, and the cleanup at the end. Nothing new was installed. The commands were already being logged and the firewall connections were already in the SIEM at level 0. The work was decoding one and promoting the other.
