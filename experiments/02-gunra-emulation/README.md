# 02: Gunra ransomware emulation

Emulating the Linux-relevant tradecraft of the Gunra ransomware group, from joint advisory [AA26-222A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-222a), against my lab. Then measuring what Wazuh sees, writing the incident report from the SIEM data, tuning, and replaying.

## Why Gunra

The advisory is co-authored by the FBI, CISA, DC3, NSA and others, and it names healthcare among the targets. The tradecraft fits a Linux lab: SSH access, credential theft from a stored vault, account takeover, log and history wiping, data theft before encryption, and a Linux encryptor. I looked at Medusa too, but most of its post-access tradecraft is Windows.

## The setup

Two victims behind pfSense, attacker over WireGuard.

- **Victim-01** is the exposed web app (Juice Shop behind nginx) and the pivot. It holds an access-control config whose key decrypts a vault of server credentials, standing in for the Hiware server in the advisory.
- **Victim-02** is a file server with 200 synthetic patient records and three dated backups.

New for this experiment: Victim-02 built from scratch, snoopy exec logging on both victims, realtime FIM on the data and identity files, and the pfSense filter log fed into Wazuh through rsyslog. Build details and every issue hit along the way are in [build-notes.md](build-notes.md).

## Files

| File | What's in it |
|---|---|
| [emulation-plan.md](emulation-plan.md) | All 36 techniques from the advisory: emulate, substitute or out of scope, predictions, Run 1 and Run 2 verdicts |
| [build-notes.md](build-notes.md) | Building Victim-02, the Victim-01 additions, exec logging, FIM, pfSense to Wazuh, and the issue log |
| [run1/runbook.md](run1/runbook.md) | How Run 1 was executed |
| [run1/results.md](run1/results.md) | Step by step scoring and findings |
| [run1/ir-report.md](run1/ir-report.md) | Incident report built from the SIEM data, checked against the attack record |
| [run1/evidence/](run1/evidence/) | Ground-truth logs from both attacker positions and the 228 alerts from the run window (two attacker-set passwords redacted) |
| [run2/results.md](run2/results.md) | Run 2 scoring, what fired, what the numbers hide, what's still missed |
| [run2/ir-report.md](run2/ir-report.md) | The same incident reconstructed from the tuned alerts |
| [run2/evidence/](run2/evidence/) | The 245 alerts and the pfSense log from the Run 2 window (passwords redacted) |
| [detections/](detections/) | Snoopy decoder, the Run 2 rules, Sigma versions, deploy and test steps, design notes, known problems |
| [coverage/](coverage/) | Before and after heatmap, ATT&CK Navigator layers for both runs |
| [config/](config/) | Wazuh and rsyslog config excerpts |

## Run 1 in short

Baseline ruleset, 2026-12-06, 14:01 to 14:05 EST. The attack took under four minutes. The build took most of the day.

| Verdict | Techniques |
|---|---|
| Detected | 6 |
| Low-signal (in the alerts, nothing flags it) | 8 |
| Logged, no alert (level 0) | 3 |
| Invisible | 6 |
| Mixed | 1 |
| Not run / out of scope | 12 |

- **The SIEM caught what the attacker changed and missed what the attacker took.** New account, changed shadow file, package install, deleted backups, encrypted files: all detected. The vault credentials, the shadow file, the records and the exfil were not.
- **The credential theft was already in the alerts.** sudo logged the full command for the vault decrypt, the shadow read and both log wipes. They sit in the alerts index as level 3 "Successful sudo to ROOT", same as any admin action.
- **The log wipe didn't work.** Everything had already shipped to the SIEM, and the truncate commands were logged before they ran.
- **The whole exfil path is in the firewall log at level 0.** Tool pull, beacons, FTP and HTTP uploads. None of it alerted.
- **The SQLi that started it all is invisible,** same as in Experiment 01.

Full write-up: [run1/results.md](run1/results.md).

## Run 2 in short

Same scripted chain, replayed against a snoopy decoder, six command rules, a network rule and a path-class web rule. 2026-12-06, 19:17 to 19:20 EST.

| Verdict | Run 1 | Run 2 |
|---|---|---|
| Detected | 6 | 21 |
| Low-signal | 8 | 2 |
| Logged, no alert | 3 | 0 |
| Invisible | 6 | 1 |
| Mixed | 1 | 0 |

- **The credential theft went from a level 3 sudo line to a level 12 alert,** about 70 seconds before the encryption started.
- **Nothing new was installed.** The commands were already being logged and the firewall connections were already in the SIEM. The work was decoding one and promoting the other.
- **Still missed:** the SQLi login (needs body logging or a WAF) and one API endpoint whose rule has a bug.
- **Not proven yet:** that the rules are quiet. Run 2 was an idle lab with only the attack in it. Several rules will over-fire on real admin work, and the network rule is scoped to where the attacker sits in this lab. Both are written up in [run2/results.md](run2/results.md).

![Coverage before and after](coverage/heatmap.png)

## Next

1. Fix the two rule bugs (100021 and the anchored 100014) and confirm them in wazuh-logtest.
2. A false-positive pass: normal admin activity, no attack, scored per rule. Then tighten.
3. Run 3 with varied tradecraft: an interactive root shell, a different archiver, exfil to an internet address, and stopping the agent before wiping logs.
