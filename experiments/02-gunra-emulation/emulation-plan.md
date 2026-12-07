# Emulation plan: Gunra (AA26-222A)

Every technique from the advisory's ATT&CK tables, and what I did with it in the lab.

- **Emulate:** run it as described, adjusted for Linux
- **Substitute:** the advisory's version needs something the lab doesn't have (Windows, AD, FortiGate), so I run the closest Linux equivalent
- **Optional:** possible, saved for a later run
- **Out of scope:** can't be emulated here

The prediction column was filled in before Run 1. Run 1 and Run 2 use the verdicts defined in [run1/results.md](run1/results.md). Run 2 is after the new detections: [run2/results.md](run2/results.md).

Source: [CISA advisory AA26-222A](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-222a).

| Tactic | ID | Technique | What Gunra did | Lab | How it runs here | Expected telemetry | Prediction | Run 1 | Run 2 |
|---|---|---|---|---|---|---|---|---|---|
| Initial Access | T1190 | Exploit Public-Facing Application | Auth bypass on FortiGate firewalls and SSL-VPN appliances (CVE-2024-55591, CVE-2025-24472). | Substitute | SQLi auth bypass on the Juice Shop login. Same outcome: skip the password, land as admin on an exposed app. | nginx access log (POST /rest/user/login, 200). No body logged. | Invisible | Invisible | Invisible |
| Persistence | T1136.001 | Create Account: Local Account | Created superuser forticloud-sync with a hard-coded password on exploited FortiOS devices. | Substitute | After root on Victim-01, create local user forticloud-sync with sudo. | auth.log user and group add, exec log, FIM on /etc/passwd. | Detected | Detected | Detected |
| Execution | T1047 | Windows Management Instrumentation | WMI used to delete volume shadow copies. | Out of scope | No Windows in the lab. Recovery inhibition is covered under T1490. |  |  | N/A | N/A |
| Execution | T1106 | Native API | Encryptor walks the file system with FindFirstFileW/FindNextFileW. | Out of scope | Binary internals. File walking is covered under T1083. |  |  | N/A | N/A |
| Execution | T1059.003 | Windows Command Shell | cmd.exe used to launch the WMI command. | Substitute | T1059.004 Unix Shell: bash over SSH for every post-access step. | Exec logging (snoopy). | Detected | Low-signal | Detected |
| Persistence | T1098 | Account Manipulation | Took over an unused account and bypassed its forced password change. | Emulate | Unused svc_legacy on Victim-02 set with chage -d 0. After root, clear the flag and set a new password. | FIM on /etc/shadow, exec log, auth.log. | Detected | Detected | Detected |
| Persistence | T1133 | External Remote Services | Used external remote services with an admin account. | Emulate | SSH in from the VPN subnet with the admin account. | auth.log sshd accepted, pfSense filter log. | Logged, no alert | Low-signal | Low-signal |
| Privilege Escalation | T1078.001 | Valid Accounts: Default Accounts | Default credentials and no lockout on an SSL-VPN appliance. | Emulate | Short password-guessing run against SSH on Victim-02. No fail2ban or lockout. | auth.log failures, brute-force rules. | Detected | Not run | Not run |
| Privilege Escalation | T1078.002 | Valid Accounts: Domain Accounts | Used an administrator account for an SSL appliance. | Substitute | T1078.003 Local Accounts: crack the Juice Shop admin hash, reuse the password on an OS account. | auth.log accepted password. | Detected | Low-signal | Low-signal |
| Stealth | T1622 | Debugger Evasion | Encryptor calls IsDebuggerPresent. | Out of scope | Binary internals. |  |  | N/A | N/A |
| Stealth | T1070.003 | Clear Command History | Cleared command history files. | Emulate | history -c, unset HISTFILE, rm ~/.bash_history. | Exec log sees rm. history -c and unset are shell builtins and never reach exec logging. | Detected | Invisible | Detected |
| Stealth | T1678 | Delay Execution | Activity timed for 10 p.m. to 6 a.m. | Emulate | Run post-access phases between 22:00 and 06:00. | Timestamps only. Tests whether an off-hours rule exists. | Logged, no alert | Not run | Not run |
| Stealth | T1679 | Selective Exclusion | Encryptor skips system dirs, system file types, ransom notes and already encrypted files. | Emulate | Same exclusion logic built into the encryptor. | FIM shows which files changed and which didn't. | Detected | Not separately observable | Not separately observable |
| Defense Impairment | T1685 | Disable or Modify Tools | Deleted system and network access logs. | Emulate | Truncate auth.log, syslog and wtmp. Variant for Run 2: stop the agent first. | Lines already shipped to Wazuh, FIM on /var/log, agent disconnect alert. | Detected | Low-signal | Detected |
| Credential Access | T1003.003 | OS Credential Dumping: NTDS | secretsdump.py against domain controllers. | Substitute | T1003.008: read /etc/shadow after root, crack offline. | Exec log, sudo log. | Logged, no alert | Low-signal | Detected |
| Credential Access | T1040 | Network Sniffing | Abused SSL-VPN traffic controls to capture VDI logins. | Optional | tcpdump on Victim-01 capturing plaintext HTTP logins from a scripted user. | Exec log, promiscuous mode kernel message. | Invisible | Not run | Not run |
| Credential Access | T1539 | Steal Web Session Cookie | Stole and reused VDI session cookies. | Substitute | Reuse the stolen admin JWT against the API. | nginx auth_present=1, rule 100005. | Logged, no alert | Detected | Detected |
| Credential Access | T1555 | Credentials from Password Stores | Stole the symmetric key from a Hiware access control server. | Emulate | /opt/accessctl on Victim-01: config.ini points at the key, vault.enc holds server credentials. | Exec log, sudo log, FIM on the directory. | Detected | Low-signal | Detected |
| Credential Access | T1003 | OS Credential Dumping | Used the stolen key to decrypt stored server passwords. | Emulate | openssl decrypt of vault.enc to get Victim-02 credentials. | Exec log (openssl with the key path in the args). | Detected | Low-signal | Detected |
| Credential Access | T1556.006 | Modify Authentication Process: MFA | Altered VDI auth portal files so a chosen OTP always passes. | Optional | Edit the Juice Shop 2FA check so one OTP always passes. | FIM on the container's app files, docker diff. | Logged, no alert | Not run | Not run |
| Discovery | T1083 | File and Directory Discovery | Walked the directory tree to find user data. | Emulate | find across data and home directories. | Exec log. | Logged, no alert | Invisible | Detected |
| Discovery | T1049 | System Network Connections Discovery | Enumerated active connections. | Emulate | ss -tunap. | Exec log. | Detected | Invisible | Detected |
| Lateral Movement | T1021.001 | Remote Services: RDP | RDP from stolen VDI sessions. | Substitute | T1021.004 SSH: Victim-01 to Victim-02 with the decrypted credentials. | auth.log on Victim-02. Same-subnet traffic never crosses pfSense. | Detected | Low-signal | Detected |
| Lateral Movement | T1021.002 | Remote Services: SMB/Admin Shares | Impacket psexec.py and smbclient.py over SMB. | Optional | Samba share on Victim-02, smbclient.py from Victim-01. | Samba logs, exec log. | Logged, no alert | Not run | Not run |
| Lateral Movement | T1550.002 / .003 | Pass the Hash / Pass the Ticket | Used NTLM hashes and Kerberos tickets. | Out of scope | No AD or Kerberos. |  |  | N/A | N/A |
| Collection | T1005 | Data from Local System | Collected documents, databases, PII and IT config data. | Emulate | Gather the synthetic patient records on Victim-02. | Exec log. | Detected | Invisible | Detected |
| Collection | T1560 | Archive Collected Data | 7-Zip, WinRAR and RClone to package data. | Emulate | tar the collected records. | Exec log, FIM on the staging dir. | Detected | Invisible | Detected |
| Collection | T1530 | Data from Cloud Storage | Pulled data from OneDrive and SharePoint. | Out of scope | No cloud tenant. |  |  | N/A | N/A |
| Collection | T1114 | Email Collection | Collected internal email. | Out of scope | No mail server. |  |  | N/A | N/A |
| Command and Control | T1105 | Ingress Tool Transfer | Downloaded an SSH tunneling tool from an external server. | Emulate | Pull a tool from a Kali-hosted HTTP server. Also scp of the pivot tooling and an apt install. | pfSense filter log, exec log, dpkg log. | Detected | Mixed | Detected |
| Command and Control | T1572 | Protocol Tunneling | SSH tunnels for persistent connections. | Emulate | Beacon stand-in back to Kali. | pfSense filter log, exec log. | Detected | Logged, no alert | Detected |
| Exfiltration | T1567 | Exfiltration Over Web Service | Archives exfiltrated to Mega. | Substitute | Upload to a Kali-hosted web server (plain HTTP). | pfSense filter log, exec log. | Logged, no alert | Logged, no alert | Detected |
| Exfiltration | T1048 | Exfiltration Over Alternative Protocol | FileZilla over FTP. | Emulate | FTP upload to a Kali FTP server. | pfSense filter log, exec log. | Detected | Logged, no alert | Detected |
| Impact | T1490 | Inhibit System Recovery | Deleted shadow copies and backups at primary and DR sites. | Substitute | Delete the backups in /srv/backups on Victim-02. Never Proxmox snapshots. | FIM, exec log. | Detected | Detected | Detected |
| Impact | T1486 | Data Encrypted for Impact | ChaCha20 + RSA-4096, files renamed .ENCRT. Windows and Linux encryptors. | Emulate | Script encrypts /srv/records with openssl chacha20 and renames files to .ENCRT. | FIM mass modify and rename. | Detected | Detected | Detected |
| Impact | T1657 | Financial Theft (ransom note) | Ransom note demanding crypto payment. | Emulate | Drop R3ADM3.txt in the encrypted directory. | FIM new file. | Detected | Detected | Detected |

## Scenario assumptions

- The Juice Shop admin's password is reused for an OS account on Victim-01.
- Victim-02 has an unused account (svc_legacy) flagged for a forced password change.
- An access-control config on Victim-01 stores the key that decrypts a vault of server credentials. This stands in for the Hiware server in the advisory.
- No fail2ban or account lockout on SSH.
- All patient data is synthetic (Synthea).

## Safety rules

- Snapshot every container before each run.
- The encryptor only touches /srv on Victim-02. Never Victim-01, which is a privileged container running Docker unconfined.
- Backup deletion only targets the fake /srv/backups. Never Proxmox snapshots.

## Not emulated

The advisory's IOCs (IPs, domains, hashes, emails, qTox IDs) can't be emulated. They could be loaded into a Wazuh CDB list to prove matching with wazuh-logtest, but that tests a lookup, not detection.
