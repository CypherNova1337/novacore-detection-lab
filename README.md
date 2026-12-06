# novacore-detection-lab

My home detection lab and the experiments I run in it.

The question behind all of it is simple. When I attack this, what does the monitoring actually see? I attack the victims, write down exactly what I did and when, then compare that against what the SIEM caught. Then I change the monitoring and run it again.

Everything here runs on one Proxmox node (novacore) on an isolated network behind pfSense. All data on the victims is synthetic.

## Experiments

| # | Experiment | What it tests | Status |
|---|---|---|---|
| 01 | [Web detection coverage](experiments/01-web-detection-coverage/) | Three attack passes against OWASP Juice Shop, default Wazuh vs. tuned, blind replay | Done |
| 02 | [Gunra ransomware emulation](experiments/02-gunra-emulation/) | The Linux-relevant tradecraft from CISA advisory AA26-222A, end to end, against two victims | Run 1 done, Run 2 next |

## The lab

- **Hypervisor:** Proxmox VE on a single i5 host
- **Firewall:** pfSense. Isolated LAN, WireGuard for access, firewall logs fed into the SIEM
- **SIEM:** Wazuh 4.9.2, single node (manager, indexer, dashboard)
- **Victim-01:** Ubuntu 22.04 LXC. nginx in front of OWASP Juice Shop in Docker. Web entry point and pivot host
- **Victim-02:** Ubuntu 22.04 LXC, unprivileged. File server holding synthetic patient records and backups
- **Attacker:** Kali, coming in over WireGuard
- **Telemetry:** Wazuh agents on both victims, file integrity monitoring, snoopy exec logging, nginx and Docker logs, pfSense filter logs

Full build notes, network layout and the troubleshooting log are in [lab/](lab/).

## How I run an experiment

1. Write down what I expect each step to produce before I run anything.
2. Check every sensor is alive first. A dead agent looks exactly like a successful evasion.
3. Run the attack with ground-truth logging, UTC timestamps on every step.
4. Score each step against the alerts: detected, low-signal, logged with no alert, or invisible.
5. Write the incident report from the SIEM data, then check it against what really happened.
6. Build detections for the gaps and replay without the attacker side knowing what changed.

## What's not in here

Credentials, keys and the attacker scripts that do real damage (the encryptor and the pivot script) stay private. The runbooks describe what they do.

## Contact

CypherNova1337. [LinkedIn](https://www.linkedin.com/in/rpittssecurity) · [GitHub](https://github.com/CypherNova1337)
