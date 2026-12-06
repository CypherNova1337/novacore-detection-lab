# Config excerpts

Only the parts that matter for this experiment. Everything else is stock Wazuh 4.9.2.

## Wazuh manager: extra log sources

Added to the manager's ossec.conf. The pfSense file is written by rsyslog (below).

```xml
<ossec_config>
  <localfile>
    <log_format>journald</log_format>
    <location>journald</location>
  </localfile>

  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/dpkg.log</location>
  </localfile>

  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/pfsense.log</location>
  </localfile>
</ossec_config>
```

Manager alert threshold is the default `<log_alert_level>3</log_alert_level>`, which is why level 0 events like pfSense passes (rule 87700) never reach the alerts index. Archives are off.

## rsyslog on the Wazuh box: pfSense converter

pfSense sends RFC 5424. Wazuh can't pre-decode that, and pfSense's BSD format leaves out the hostname, which shifts every field. So rsyslog takes UDP 514, rewrites each line into the classic `timestamp hostname program[pid]:` shape, and writes it to a file the manager reads.

/etc/rsyslog.d/10-pfsense.conf:

```
module(load="imudp")
input(type="imudp" port="514")
template(name="WazuhPf" type="string" string="%TIMESTAMP% %HOSTNAME% %APP-NAME%[%PROCID%]: %msg:::drop-last-lf%\n")
if $fromhost-ip == '10.0.0.1' then {
  action(type="omfile" file="/var/log/pfsense.log" template="WazuhPf")
  stop
}
```

The built-in RSYSLOG_TraditionalFileFormat doesn't work here. It leaves out the colon after the PID because RFC 5424 tags don't carry one.

/etc/logrotate.d/pfsense rotates it daily, keeps 7, compresses.

## Agents: FIM

Realtime syscheck on both victims, set inside `<syscheck>` in each agent's ossec.conf.

| Victim | Watched in realtime |
|---|---|
| Victim-01 | /opt/accessctl, /etc/passwd, /etc/shadow, /etc/sudoers, /etc/group |
| Victim-02 | /srv/records, /srv/backups, /etc/passwd, /etc/shadow, /etc/sudoers, /etc/group |

Not watched in Run 1: /var/log. That's why the log truncation raised no FIM alert.

## Victims: rsyslog

`$RepeatedMsgReduction off` on both victims. Ubuntu ships it on, which folds identical consecutive lines into "message repeated N times" and hides how many times a command ran.

## pfSense

- Status > System Logs > Settings: RFC 5424, remote logging to 10.0.0.10:514, Firewall Events.
- Log Firewall Default Blocks off, to cut home-network noise on the WAN.
- Logging on for the LAN and WireGuard allow rules.
