# Incident Report: Ransomware intrusion on the records segment

Lab exercise. All patient data is synthetic and all hosts are lab assets.

The investigation sections below were built only from what a defender would have: the Wazuh alerts and the pfSense firewall log. I ran the attack myself, so this isn't a blind investigation. The point was to see how much of the intrusion the monitoring alone could reconstruct. The last section checks it against what actually happened. A blind version, written by someone who didn't run the attack, comes with Run 2.

- **Incident ID:** LAB-2026-1206-01
- **Activity window:** 2026-12-06, 14:01 to 14:05 EST
- **Severity:** High. Records encrypted, backups destroyed, theft of the records likely.
- **Status:** Contained (lab reset from snapshots). Detection work open.

## Summary

An attacker got into the web application on Victim-01, logged into the host with a reused password, took root, pulled stored service credentials out of a local vault, and created a backdoor admin account. From there they moved to the file server, Victim-02, took over a dormant account, read the shadow file, sent data out to an external address, deleted the backups and encrypted the patient records. They wiped the local logs on both hosts on the way out.

The whole thing took under four minutes.

The alerts that would have gotten attention were the backdoor account, the account takeover, the package install, the backup deletion and the encryption. The credential theft and the log wiping were recorded in full, but only in routine sudo alerts that nothing flags. The data theft is only in the firewall log, at a level that doesn't create alerts.

## Affected systems and accounts

| Asset | Role in the incident |
|---|---|
| Victim-01 (10.0.0.100) | Web app host. Entry point and pivot |
| Victim-02 (10.0.0.101) | File server with the records and backups. Target |
| itadmin (Victim-01) | Admin account used for host access. Compromised |
| forticloud-sync (Victim-01) | Created by the attacker. Has sudo. Not legitimate |
| backupsvc (Victim-02) | Service account used to reach the file server. Compromised |
| svc_legacy (Victim-02) | Dormant account. Password changed and forced reset removed by the attacker |

## Timeline (EST)

All from Wazuh alerts unless marked as firewall. An SSH login as itadmin from 10.100.0.2 at 14:01:01 is left out: that was my pre-run reachability check, not part of the attack.

| Time | Host | Event |
|---|---|---|
| 14:01:55 | V1 | Authenticated request to /api/Users from 10.100.0.2 (rule 100005). Valid token, but no login from that address before it. First sign of trouble |
| 14:02:04 | V1 | SSH login as itadmin from 10.100.0.2 |
| 14:02:14 | V1 | itadmin runs sudo |
| 14:02:24 | V1 | itadmin runs, as root: `cat /opt/accessctl/config.ini` and an openssl decrypt of `/opt/accessctl/vault.enc` using `/opt/accessctl/master.key`. The stored service credentials were read here |
| 14:03:02 | V1 | itadmin, as root, creates forticloud-sync, sets its password and adds it to sudo. New user and group alerts, FIM changes to passwd, shadow and group (HIPAA integrity tags) |
| 14:03:23 | V1 | itadmin installs sshpass with apt. dpkg alerts at 14:03:51 to 14:03:56 |
| 14:04:14 | V2 | SSH login as backupsvc from 10.0.0.100. Lateral movement from Victim-01 |
| 14:04:15 | V2 | backupsvc, as root, clears the forced password change on svc_legacy and sets a new password. FIM change to /etc/shadow |
| 14:04:16 | V2 | backupsvc, as root, runs `head -5 /etc/shadow` |
| 14:04:17 | Firewall | V1 to 10.100.0.2:8000. Looks like a tool download |
| 14:04:17 to 14:04:27 | Firewall | V1 to 10.100.0.2:2222, five connections. Looks like beaconing |
| 14:04:36 | Firewall | V2 to 10.100.0.2:2121 plus a passive data port. FTP upload |
| 14:04:41 | Firewall | V2 to 10.100.0.2:8443. Second upload |
| 14:04:42 | V2 | backupsvc, as root, deletes the three archives in /srv/backups. Three FIM deletions |
| 14:04:42 | V2 | backupsvc, as root, runs `/tmp/.crypto-sim.sh encrypt /srv/records` |
| 14:04:42 to 14:04:55 | V2 | Every record replaced with a .ENCRT copy, originals deleted, ransom note R3ADM3.txt written. 97 FIM alerts in about 13 seconds |
| 14:04:54 | V2 | backupsvc, as root, truncates auth.log, syslog and wtmp |
| 14:05:08 | V1 | itadmin, as root, truncates auth.log, syslog and wtmp |

## Entry point

The first sign is the /api/Users request at 14:01:55. It carried a valid admin token, but there was no login from that address to account for it. That points to an authentication bypass in the web app. Nine seconds later the same address logged into itadmin over SSH on the first try, with no failed attempts before it. So the attacker already had the password, which means the web compromise gave them a credential that also worked for the OS account.

## What the evidence couldn't show

- **The bypass itself.** nginx doesn't log request bodies, so the login request that produced the token isn't in the record. It's inferred from what came after.
- **The second API read.** Only /api/Users is covered by a rule. Anything else the token touched isn't in the alerts.
- **Discovery and staging.** No alerts for looking around either host or for packaging the records. These commands didn't go through sudo.
- **What was taken and how much.** The firewall shows connections to 10.100.0.2 but no byte counts. The records were probably taken, since the uploads came right before the encryption, but the size can't be confirmed.
- **Shell history clearing.** Nothing recorded.

The log wiping didn't hide anything. Both truncate commands were recorded before they ran, and everything before them had already been sent to the SIEM.

## Indicators (lab)

- forticloud-sync account on Victim-01, created 14:03:02
- svc_legacy password changed and forced reset cleared on Victim-02
- `*.ENCRT` files and `R3ADM3.txt` in /srv/records
- `/tmp/.crypto-sim.sh` on Victim-02
- Connections from 10.0.0.100 and 10.0.0.101 to 10.100.0.2 on 8000, 2222, 2121 and 8443
- SSH to itadmin from 10.100.0.2, SSH from 10.0.0.100 to backupsvc

## Impact

- Patient records on Victim-02 encrypted
- Local backups destroyed
- Records likely stolen before encryption
- Backdoor admin account on Victim-01
- Credentials stored on Victim-01 exposed, including backupsvc's

## Recommendations

**Recovery**
- Isolate both hosts.
- Disable itadmin and backupsvc, delete forticloud-sync, reset svc_legacy.
- Restore the records from an off-host backup. The on-host copies are gone, which is exactly why backups need to live somewhere else.
- Rotate every credential that was in the vault or reachable from either host.

**Detection, in order**
1. Alert on sudo commands that touch secrets or logs. The credential theft and both log wipes were in the alerts already, filed as routine sudo. A rule on the command line would have flagged the vault decrypt two minutes before the encryption.
2. Decode the exec logs. Every command is being captured on both hosts but nothing parses it, so discovery and staging never reach a rule.
3. Alert on connections from the server segment to outside addresses. The tool download, beacons and both uploads were all in the firewall log.
4. Cover the class of sensitive API endpoints instead of one path.
5. Watch /var/log and alert when an agent disconnects.
6. Log request bodies on login endpoints or put a WAF in front, so an auth bypass leaves a trace.

**Hygiene**
- Stop setting passwords on the command line. The attacker's own passwords for forticloud-sync and svc_legacy ended up in the SIEM in plaintext because they were passed through `chpasswd` inside a sudo command. An admin doing the same thing leaks real passwords to everyone who can read the alerts.

## Checked against the attack record

**Reconstructed correctly:** the web app as the entry point, credential reuse for SSH, the vault decrypt, the backdoor account, the move to the file server and where it came from, the svc_legacy takeover, the shadow read, the outbound transfers, the backup deletion, the encryption and both log wipes.

**Missed:** the SQL injection login itself, the second API endpoint, discovery on both hosts, staging and archiving the records, clearing shell history, and the transfer of the encryptor from Victim-01 to Victim-02.

**Bottom line:** with only these alerts, a defender would know what was changed and roughly what was taken. They'd have to assume the worst about how much, because nothing measured the data leaving. Almost every step was recorded somewhere. Only the steps that changed something on disk raised an alert anyone would act on.
