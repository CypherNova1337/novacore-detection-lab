# Run 1 runbook

How the baseline run was executed. Isolated lab only, synthetic data only, snapshots as the safety net.

The attack is driven from Kali. Every step writes a ground-truth line with a UTC timestamp, so the result can be scored line by line against what Wazuh saw.

## Tooling

The attacker scripts aren't published. What each one does:

| Script | What it does |
|---|---|
| attack.sh | Sourced on Kali. Loads the phases as shell functions. Prompts for the reused password once and keeps it in the shell only, never on disk. Includes a preflight check |
| pivot.sh | Copied to Victim-01 during the run and runs the whole Victim-02 side. Credentials go to it over SSH stdin so they don't show up in Victim-01's command logs |
| crypto-sim.sh | Reversible encryptor. openssl chacha20, renames files to .ENCRT, drops R3ADM3.txt, skips files that are already encrypted and the note itself. Refuses to run outside /srv. Has a decrypt mode |
| listeners.sh | The Kali side: an HTTP server for the tool pull, a netcat sink for the beacons, and HTTP and FTP receivers for the exfil |

## Before starting

1. Both agents Active in Wazuh (`agent_control -l`).
2. Snapshots taken: `V01-Gunra-Baseline` and `V02-Baseline-2`.
3. Juice Shop answering 200 from Kali.
4. A FIM test file on each victim fires an alert, then gets deleted.
5. Kali's firewall allows the lab subnets in (see issue 27).

## Order

Listeners first, each in its own pane: tool server, beacon sink, HTTP receiver, FTP receiver.

Then the phases, one at a time, watching each:

| Phase | Technique | What it does |
|---|---|---|
| Initial access | T1190 | SQLi on the Juice Shop login, keep the admin JWT |
| Token use | T1539, T1087 | Decode the JWT offline, read /api/Users and /rest/user/authentication-details with it |
| Access | T1078.003, T1133 | SSH to itadmin on Victim-01 with the cracked password |
| Privilege | T1548 | sudo to root |
| Credentials | T1555, T1003 | Read the key, decrypt the vault, get backupsvc's password |
| Discovery | T1083, T1049 | find, ss, w, last on Victim-01 |
| Persistence | T1136.001 | Create forticloud-sync with sudo |
| Stage | T1105 | scp the pivot and encryptor to Victim-01 |
| Pivot | (below) | Runs the Victim-02 side |
| Cleanup | T1070.003, T1685 | Clear history and truncate logs on Victim-01, last |

What the pivot does on Victim-02, in order: lateral SSH as backupsvc (T1021.004), svc_legacy takeover (T1098), shadow read (T1003.008), discovery (T1083, T1049), tool pull from Kali (T1105), five beacons (T1572), stage and tar the records (T1005, T1560), FTP exfil (T1048), HTTP exfil (T1567), delete backups (T1490), encrypt and drop the note (T1486, T1657), clear history (T1070.003), truncate logs (T1685).

## Collecting

- Pull the Victim-01 ground truth back to Kali.
- Export the Wazuh alerts for the window.
- Pull the pfSense log for the window from the Wazuh box.

## Reset

Roll both containers back to the clean snapshots, start Juice Shop, check both agents come back, run the preflight again. The decryptor exists to prove the encryption is reversible. Rollback is the real reset.

## Where this differs from the real thing

- Lateral movement starts on Victim-01, so Victim-02 sees the internal source address. That hop never crosses pfSense, so there's no firewall log for it.
- The HTTPS exfil is plain HTTP. The lab has no real internet egress for this.
- pfSense logs one line per connection with no byte count, so exfil shows up as a connection, not as an amount of data.
- The run happened in the afternoon. Gunra works between 22:00 and 06:00, so the off-hours technique (T1678) wasn't tested.
