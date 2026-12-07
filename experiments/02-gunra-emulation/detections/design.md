# Why the detections are built this way

Two things drove every choice: what this lab can actually run, and what Run 1 showed about where detection failed.

## Snoopy for command logging, not auditd or Sysmon for Linux

auditd is the usual answer for Linux command visibility, and it doesn't work here. The audit subsystem isn't namespaced. In an unprivileged LXC it won't start (issue 23). In a privileged one it would register with the host kernel and pick up events from the hypervisor and every other guest, which ruins per-host attribution.

Sysmon for Linux and eBPF tools like Falco need the same kernel access the containers restrict, and they bring their own collection pipeline. Snoopy is a preloaded library. It runs inside the container, logs every exec to syslog, and syslog already goes to Wazuh. One library, no new pipeline.

The costs:
- It's userland, so root can turn it off.
- It never sees shell builtins like `history -c` typed into an interactive shell.
- In Run 2, commands run as root under `sudo sh -c` only showed up as the sudo line, not as their own lines. The rules caught them because the whole command was in that string.

On a VM or bare metal, auditd is the right answer and the upgrade path.

## Native Wazuh XML first, Sigma alongside

Wazuh matches rules as logs arrive, within a second or two. That's what Run 1 measured and what Run 2 had to be compared against. Sigma converts to indexer queries that run against stored data, which is a different model, and Sigma can't express a decoder. The biggest gap in Run 1 was a decoding problem, not a rule problem.

So the XML decoder and rules are what runs. The Sigma files are published next to them so the logic ports to Splunk, Elastic or Sentinel. The decoder, the FIM detections and anything frequency-based stay Wazuh-only, because there's no clean Sigma equivalent and shipping Sigma that doesn't really fire would be worse than none.

## PCRE2 in the decoder, os_regex in the rules

A snoopy line has nested parentheses and optional fields that os_regex handles badly, so the decoder uses PCRE2. Rules can't take PCRE2 at all (issue 12), so they match on the already-extracted fields with os_regex. Parse once with the stronger engine, then match cheaply.

## Behavior over indicators, mostly

The easy way to detect a named group is to load its indicators: IPs, hashes, the forticloud-sync account name, the .ENCRT extension, the ransom note name. That would light up on this exact sample and miss the next variant. Experiment 01 already showed that matching known strings catches noise and misses an attacker using valid credentials and known paths.

So the command rules key on actions: reading a credential store, truncating a log, creating an account, archiving data, writing to a raw socket. Those should hold whatever tool the next variant uses.

The network rule is the exception, and I'm calling it out. 100020 alerts on the victim subnet talking to the VPN subnet, which is where the attacker sits in this lab. That's a lab-specific rule. In Run 2 it caught every attacker connection and missed Victim-01 pulling a package from an internet mirror, because that destination isn't in the rule. The real-network version is an egress allowlist: servers in the records segment talk to a short list of destinations, and anything else alerts.

## A firewall rule, not a new IDS

The usual upgrade for network visibility is Suricata or Zeek. This host can't spare the memory. It's one i5 running pfSense, the full Wazuh stack and both victims, and Wazuh has about 2.8 GiB.

Run 1 showed the network data was already there. Every exfil and C2 connection reached pfSense and sat in the log at level 0. A four-line rule turned all of it into alerts with no new infrastructure. Suricata would add payload detail and is the next step when there's hardware for it. For the question Run 1 asked, whether exfil and C2 are visible at all, connection metadata answers it.

## A level 0 base rule with detections chained to it

All the snoopy rules hang off 100010, which matches any decoded command at level 0. That's how Wazuh's own web rules work: 31108 carries the raw request at level 0 and the real detections chain above it. It keeps the raw command stream out of the alert feed, puts the parse in one place, and new detections don't have to re-match the line.

## Adding alerts on actions, not turning up the volume

Every SSH login and every sudo already lands at level 3. The tempting fix is to raise those until they alert, which buries an analyst in session noise. Instead, the low-signal session events stay where they are, and a small number of alerts fire on the specific actions that separate an intrusion from normal admin work.

## False positives

The rules are deliberately a little broad. The lab has a known-clean baseline, so Run 2 measures the real catch rate first. The [detections README](README.md#known-problems) lists where each one will over-fire on a real network. The order is: prove the rule catches the technique, then prove it's quiet, then tighten it. Run 2 did the first step. The false-positive pass is next.
