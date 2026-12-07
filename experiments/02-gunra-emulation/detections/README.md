# Detections

## Files

| File | What it is |
|---|---|
| [local_decoder.xml](local_decoder.xml) | Snoopy decoder. Pulls login, source IP, user, cwd and the command out of each line |
| [local_rules_additions.xml](local_rules_additions.xml) | The Run 2 rules: 100010 to 100016 (commands), 100020 (network), 100021 (web) |
| [run1-ruleset-export.csv](run1-ruleset-export.csv) | Custom rules in place for Run 1 (100001 to 100008), exported from the dashboard |
| [sigma/](sigma/) | Sigma versions of the rules that port to other SIEMs |
| [deploy.md](deploy.md) | Install steps and wazuh-logtest test lines |
| [design.md](design.md) | Why it's built this way |

## Rules

| ID | Level | Catches | Run 2 |
|---|---|---|---|
| 100010 | 0 | Any snoopy command. Base for the rest, never alerts by itself | n/a |
| 100011 | 12 | Commands touching credential stores or secret files | Fired on the vault decrypt and the shadow read |
| 100012 | 6 | find, ss, netstat, ip, who, last, arp, lsof | Fired on discovery on both hosts |
| 100013 | 12 | bash_history, truncate, shred, wtmp, auth.log, syslog | Fired on history clearing and log truncation on both hosts |
| 100014 | 10 | useradd, adduser, usermod, chpasswd, passwd, chage | Fired on the svc_legacy reset. **Missed** forticloud-sync (see below) |
| 100015 | 8 | tar, zip, 7z, rclone, gzip | Fired on the staging |
| 100016 | 8 | /dev/tcp, ftp:, --data-binary, ncat, socat | Fired on the beacons and both uploads |
| 100020 | 10 | pfSense pass from 10.0.0.0/24 to 10.100.0.0/24 | Fired on all nine attacker connections |
| 100021 | 8 | Token use on a class of sensitive API paths | **Never fired** (see below) |

Run 1's rules (100001 to 100008) stay in place.

## Known problems

**100021 never fires.** It uses `<field name="auth_present">1</field>`, but `auth_present` is text in the nginx line, not a decoded field. 100005, which works, matches it with `<match>auth_present=1</match>`. Change 100021 to the same `<match>` and test against a real authentication-details line from Run 2.

**100014 missed the backdoor account.** It's anchored on `^useradd`, and the useradd ran inside `sudo sh -c '...'`, so the logged line starts with `sudo`. Drop the anchors, or match on ` useradd ` anywhere. The default rules (5902, 5901) still caught the account.

**Duplicate rows.** One action can fire the same rule two or three times: once on the `bash -c` wrapper, once on the `sudo` line, and once on the pivot host's `ssh` command that carries it. Worth a frequency rule or dedupe before an analyst sees it.

**Not tested for false positives yet.**
- 100011 matches `master`, `shadow` and `vault` anywhere. `git checkout master` would fire at level 12. Tighten to full paths.
- 100012 fires on any find or ss. Admins run those constantly. Probably needs a burst threshold or an off-hours condition.
- 100013 fires on any truncate. Logrotate and cleanup scripts will trip it.
- 100020 is scoped to the lab's attacker subnet. On a real network it should be an egress allowlist for the server segment. In Run 2, Victim-01 pulled a package from an internet mirror and nothing alerted.

Next step is a normal-activity window with no attack, scored per rule, then tightening.
