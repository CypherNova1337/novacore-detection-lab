# Run 1 evidence

| File | What it is |
|---|---|
| groundtruth-kali.log | Every attacker step run from Kali, UTC timestamps. The preflight lines before 19:01:46 are reachability checks, not part of the attack |
| groundtruth-v1.log | Every step the pivot ran from Victim-01 against Victim-02, UTC |
| run1-alerts.redacted.jsonl | All 228 Wazuh alerts from the run window, one JSON object per line, exported from the dashboard. Timestamps are EST |

Two values are replaced with `[REDACTED]`: the passwords the attacker set for forticloud-sync and svc_legacy. Both were captured in plaintext because sudo logged the full `chpasswd` command. Nothing else was changed.

Not included: the pfSense log for the window. Its relevant lines (tool pull, beacons, FTP and HTTP uploads) are summarized in [../results.md](../results.md).

Quick look at the alerts:

```
jq -r '[.timestamp, .agent.name, .rule.id, .rule.level, .rule.description] | @tsv' run1-alerts.redacted.jsonl
```
