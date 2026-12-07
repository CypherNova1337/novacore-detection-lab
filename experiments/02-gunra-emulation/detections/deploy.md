# Deploy and test

Decoding and rule matching both happen on the Wazuh manager (10.0.0.10). Nothing gets installed on the agents for this.

## Install

1. Copy the decoder to the manager:
   ```
   scp local_decoder.xml root@10.0.0.10:/var/ossec/etc/decoders/local_decoder.xml
   ```
2. Append the three `<group>` blocks from local_rules_additions.xml to the end of /var/ossec/etc/rules/local_rules.xml. Keep the existing rules (100001 to 100008).
3. Fix ownership and permissions on both files, or the manager quietly falls back to the default ruleset (lab issue 14):
   ```
   chown wazuh:wazuh /var/ossec/etc/decoders/local_decoder.xml /var/ossec/etc/rules/local_rules.xml
   chmod 660 /var/ossec/etc/decoders/local_decoder.xml /var/ossec/etc/rules/local_rules.xml
   ```
4. Test with wazuh-logtest (below), then restart and check for XML errors:
   ```
   systemctl restart wazuh-manager
   grep -iE 'error|critical' /var/ossec/logs/ossec.log | tail
   ```

## Test lines

Paste each into `/var/ossec/bin/wazuh-logtest`. Phase 2 should show the decoder, phase 3 the rule.

Credential access, decoder snoopy-ssh, rule 100011:
```
Dec  6 19:30:00 victim-01 snoopy[1]: [login:itadmin ssh:(10.100.0.2 22 10.0.0.100 22) sid:1 tty:(none) ((none)/(none)) uid:root(0)/root(0) cwd:/root]: openssl enc -d -aes-256-cbc -in /opt/accessctl/vault.enc -pass file:/opt/accessctl/master.key
```

Discovery, rule 100012:
```
Dec  6 19:30:01 victim-02 snoopy[1]: [login:backupsvc ssh:(10.0.0.100 22 10.0.0.101 22) sid:1 tty:(none) ((none)/(none)) uid:backupsvc(1000)/backupsvc(1000) cwd:/home/backupsvc]: ss -tunap
```

Log tampering, rule 100013:
```
Dec  6 19:30:02 victim-02 snoopy[1]: [login:backupsvc ssh:(10.0.0.100 22 10.0.0.101 22) sid:1 tty:(none) ((none)/(none)) uid:root(0)/root(0) cwd:/root]: truncate -s0 /var/log/auth.log
```

Account creation, rule 100014:
```
Dec  6 19:30:03 victim-01 snoopy[1]: [login:itadmin ssh:(10.100.0.2 22 10.0.0.100 22) sid:1 tty:(none) ((none)/(none)) uid:root(0)/root(0) cwd:/root]: useradd -m -s /bin/bash forticloud-sync
```

Staging, rule 100015:
```
Dec  6 19:30:04 victim-02 snoopy[1]: [login:backupsvc ssh:(10.0.0.100 22 10.0.0.101 22) sid:1 tty:(none) ((none)/(none)) uid:root(0)/root(0) cwd:/srv]: tar czf /tmp/.stage/records.tgz -C /srv records
```

Network, decoder pf, rule 100020:
```
Dec  6 19:30:05 pfSense.lab.local filterlog[1]: 1,89,,1,vtnet1,match,pass,in,4,0x0,,64,1,0,DF,6,tcp,60,10.0.0.101,10.100.0.2,40000,8443,0,S,1,,64240,,mss
```

Agent noise, decoder snoopy-local, should stop at 100010 with no alert:
```
Dec  6 19:30:06 victim-02 snoopy[1]: [login:(unknown) ssh:((undefined)) sid:1 tty:(none) ((none)/(none)) uid:root(0)/root(0) cwd:/var/ossec]: grep ^udp
```

Note the 100014 test line starts with `useradd`. In the real run it was wrapped in `sudo sh -c`, which is why the rule missed. Add a wrapped version of each test line too.

## Notes

- The Wazuh agent runs its own commands from cwd /var/ossec with `login:(unknown)`. The rules key on commands the agent doesn't run. If agent noise slips through, add `<field name="cwd" negate="yes">^/var/ossec</field>` to the rule.
- os_regex in a `<field>` uses `|` for OR. If a rule won't match in logtest when the line looks right, split the alternation into sibling rules.
- Reserved field names (srcip, dstip, action, url and others) take their own tags in rules, like `<action>` and `<url>`, not `<field name>` (lab issue 29).
- Decoders take PCRE2 as `<regex type="pcre2">`, never a bare `<pcre2>` element (lab issue 28).
