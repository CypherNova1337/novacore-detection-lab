# Troubleshooting log

Everything that broke while building and running the lab. Issues 22 and up came out of the Gunra build and are written up in more detail in [the Gunra build notes](../experiments/02-gunra-emulation/build-notes.md#issue-log).

## Build

**1. Proxmox web UI unreachable after install.**
The installer bound the management bridge to a NIC that wasn't plugged in. Fixed from the local console by pointing vmbr0 at the active interface in /etc/network/interfaces and restarting networking.

**2. `sudo: parse error in /etc/sudoers`.**
A manual edit broke the syntax and locked out sudo. Booted to a single-user root shell and fixed it with visudo. Lesson: always edit sudoers with visudo.

**3. `add-apt-repository` not found.**
Minimal Debian 12 images don't ship software-properties-common. Installed it before adding repos.

**4. Host stuck in a boot loop with the disk at 100%.**
Logs and leftover ISOs filled the root partition and the display manager crashed on every boot. From the recovery shell: disabled gdm, vacuumed the journal down to 100M, grew the virtual disk by 30 GB, removed the swap partition, extended the root partition with cfdisk and grew the filesystem with resize2fs.

**5. `wazuh-dashboard.service` doesn't exist.**
The disk-full crash killed the Wazuh installer partway through, before it wrote the dashboard's unit file. `dpkg --configure -a`, then re-ran the installer with `-a`. It's idempotent, so it filled in what was missing.

**6. Port forward timing out.**
I was hitting the wrong pfSense WAN address (.9 instead of .19). Checked the DHCP lease and used the right one.

**7. Dashboard login loop, "invalid username or password".**
The disk crash also desynced Wazuh's internal service accounts from the indexer, so the dashboard couldn't authenticate to its own backend and rejected every login. Regenerated all internal passwords with `wazuh-passwords-tool.sh -a`, set the admin password, restarted the dashboard and logged in from a private window to get around cached sessions.

**8. Console login rejected on the Wazuh box.**
I was using the dashboard's admin account at the OS console. That account only exists inside the web app. The console needs a real Linux account.

**9. WireGuard sends but never receives.**
Kali showed bytes sent and zero received. The public key in the pfSense peer config didn't match the key Kali's wg0 was actually using, so pfSense silently dropped everything. Took the key from `sudo wg` on Kali, updated the peer, pinged 10.0.0.1 to trigger the handshake.

**10. Docker exits with status 243 inside the LXC.**
Proxmox blocks a nested container from loading the docker-default AppArmor profile. Turned on nesting for the container, removed the half-created container holding the name, and started Juice Shop with `--security-opt apparmor=unconfined`.

## Detection

**11. Nuclei "invisible" to the SIEM.**
Nothing in nginx or Wazuh during a Nuclei scan. I'd run it without `-u`, so it never sent anything. Looked exactly like a detection gap. Lesson: confirm the attack actually left the attacker before deciding the SIEM missed it.

**12. XML error 1113 and a dashboard lockout after saving a rule.**
Two mistakes in local_rules.xml. `<pcre2>` is a decoder option and isn't allowed inside a rule, and `<if_sid>` lists can't have spaces after the commas. Used `<regex>` and removed the spaces.

**13. Custom rule never fires.**
wazuh-logtest showed the log parsing fine but stopping at rule 31108, "Ignored URLs/simple queries", which is level 0. My rule only chained off 31100, so 31108 swallowed plain requests first. Chained the custom rule to 31108 and the web attack rules too:
`<if_sid>31100,31101,31104,31105,31108,31120,31152,31164</if_sid>`

**14. Valid rules ignored after editing as root.**
Rewriting local_rules.xml as root changed its owner to root:root. The wazuh service account couldn't read it and the manager silently fell back to the default ruleset. After every edit:
```
chown wazuh:wazuh /var/ossec/etc/rules/local_rules.xml
chmod 660 /var/ossec/etc/rules/local_rules.xml
systemctl restart wazuh-manager
```

## After reboots

**15. "Wazuh dashboard server is not ready yet."**
The indexer took longer than systemd's default start timeout to recover its shards on a cold boot, and starting everything at once made it worse. Added a drop-in with `TimeoutStartSec=300`, started the indexer alone, checked `_cluster/health`, then brought up the manager, filebeat and dashboard one at a time.

**16. 502 from nginx after a reboot.**
nginx came back on boot but Juice Shop didn't. It was deployed without a restart policy. `systemctl enable --now docker`, `docker start juiceshop`, `docker update --restart unless-stopped juiceshop`.

## From the Gunra build

| # | Problem | Fix |
|---|---|---|
| 22 | New container came up on the WAN bridge with no IP | Moved it to vmbr1 with a static IP. Now I run `pct config <id>` before first start |
| 23 | auditd won't start in an unprivileged LXC | Expected. Audit isn't namespaced. Switched to snoopy |
| 24 | Both agents stuck disconnected after a manager restart | They hung on a key request while the manager was down. Restarted the agents. Now part of pre-flight |
| 25 | rsyslog folding repeated snoopy lines into "message repeated N times" | Turned off `$RepeatedMsgReduction` on both victims |
| 26 | pfSense logs reaching Wazuh but not decoding | BSD format has no hostname field. Switched pfSense to RFC 5424 and put rsyslog in front of Wazuh to rewrite it |
| 27 | C2 and exfil silently failing while ping worked | ufw on Kali was dropping new inbound TCP. Allowed the lab subnets |
| 28 | Manager wouldn't start after adding the snoopy decoder | A bare `<pcre2>` element isn't valid. Decoders take `<regex type="pcre2">` |
| 29 | Rules rejected with "Field 'action' is static" | Reserved fields like action and url use their own tags, not `<field name>` |
