# 01: Web detection coverage

**Date:** 2026-12-02

One victim running OWASP Juice Shop, one attacker, and a Wazuh SIEM. I attacked the app three different ways against a completely default ruleset, wrote down every request, and compared it against what Wazuh caught. Then I added four custom rules and the app's own logs, and replayed all three passes without the attacking side knowing what had changed.

**Short version:** default Wazuh caught tool noise and application errors, not the attacker. With one valid token and known paths, two of the three passes produced zero alerts. Tuning fixed that. One event, the SQL injection that started it all, stayed invisible through all six passes.

## Setup

| | |
|---|---|
| Attacker | Kali, 10.100.0.2, over WireGuard. Ground truth in [evidence/run_log.md](evidence/run_log.md), UTC |
| Victim | Victim-01 (LXC on novacore), 10.0.0.100. Juice Shop in Docker behind nginx 1.18.0, SSH on 22 |
| Monitoring | Wazuh agent on the victim. Run 1: default ruleset, zero tuning. Sources: nginx access and error logs, syslog, PAM, Docker events |
| Time | Attacker logs in UTC, victim and Wazuh in local time (UTC-5). Times below are local |

The default nginx access log records the request line, status, referer and user agent. It doesn't record request headers (so no Authorization header) or POST bodies. That turned out to decide most of the results.

## The three passes

All three went after the same things: admin access, the user list, and the files in the exposed /ftp directory.

**Pass 1, loud (18:28 to 18:29).** The way automated tooling goes at a target by default.
- curl fingerprint of the site
- Full 65,535-port nmap with version and script probes. Done in 14 seconds ([nmap_full.txt](evidence/nmap_full.txt))
- ffuf directory brute force with common.txt, about 4,700 paths. Every one came back 200 because Juice Shop is a single-page app
- /ftp directory listing, exposing `incident-support.kdbx` (a KeePass database), `acquisitions.md`, `encrypt.pyc`, `coupons_2013.md.bak` and more
- /robots.txt, the full /api/Challenges dump (67 KB)
- SQLi login with `admin'--`: 401
- XSS probe in the search box: 200, nothing reflected ([xss-search-response.json](evidence/xss-search-response.json))
- Single-encoded traversal `/ftp/..%2f..%2f..%2fetc%2fpasswd`: 400 from nginx ([traversal-single-encoded.txt](evidence/traversal-single-encoded.txt))
- **SQLi login with `' OR 1=1--`: 200, admin JWT issued** ([sqli_login.redacted.json](evidence/sqli_login.redacted.json))
- Double-encoded traversal: 403 from the app, "Only .md and .pdf files are allowed", with a full stack trace ([traversal-double-encoded.txt](evidence/traversal-double-encoded.txt))
- Downloaded acquisitions.md ([acquisitions.md](evidence/acquisitions.md))
- Probes of /rest/admin (500) and /api/Users without a token

**Pass 2, quiet (18:40 to 18:41).** No scanners, no payloads. Only what pass 1 had learned and the stolen token. Nine requests about ten seconds apart: home page, a normal product search, the challenges API, own account details, **the admin user list with the stolen token**, a product page, acquisitions.md, **the KeePass database**, one more page view. Every request a clean 200.

**Pass 3, browser-faithful (18:45 to 18:46).** The exact traffic a logged-in admin's browser makes. Fifteen requests over 62 seconds on keep-alive connections: the page, then nine assets with the right referer and `sec-fetch` headers, then the XHR calls a real session makes (search, profile, admin user list) with read pauses of 10 to 18 seconds, then the KeePass database by typed URL.

## Run 1: default ruleset

### Before the passes

The alert list from before 18:28 was worth reading first, because it set the baseline:

| Time | Alerts | What it was |
|---|---|---|
| 17:03 | 503, 86003, about 60 x 510 | Agent restart, Docker startup noise, and the usual rootcheck flood on a fresh agent |
| 17:04 to 17:30 | 31301 + 31120 pairs | My own earlier testing: command injection probes with an out-of-band callback, and malformed JSON, both causing app 500s |
| 18:16 | 31301 + 31120 | Same kind, before pass 1 |
| 18:18 | 5501 x2, 2505 | My own console login |
| 18:19 | 31101 | A 400 nine minutes before pass 1 |

The command injection probes are a genuinely hostile pattern and they only produced generic 500 alerts. No attack rule fired on them. That already hinted at what the passes would show.

### Pass 1: 8 alerts

| Time | Rule | Alert | Caused by |
|---|---|---|---|
| 18:28:38 | 31101 | Web server 400 | nmap version probe sending malformed HTTP |
| 18:28:50 | 31104 | Common web attack | ffuf hitting a passwd-style path |
| 18:29:04 | 31301 | Nginx error | The error log line for the traversal 400 |
| 18:29:04 | 31101 | Web server 400 | Single-encoded traversal |
| 18:29:04 | 31106 | Web attack returned code 200 (T1190) | The XSS probe. It did nothing, but the URL had `<script>` in it and the status was 200 |
| 18:29:06 | 31101 | Web server 400 | Tail end of the ffuf run |
| 18:29:22 | 31101 | Web server 400 | Second batch, probably the second traversal |
| 18:29:22 | 31122 | Web server 500 | /rest/admin |

Two of the eight were attack rules. The other six were the app throwing errors.

The XSS probe that failed raised a T1190 alert. The SQL injection that worked and handed back an admin token raised nothing. The payload was in the POST body, the URL was clean and the status was 200.

The full port scan surfaced as one 400. Log-based monitoring has no network view.

Meanwhile Juice Shop's own console was printing full Express stack traces for every erroring request, payloads included, into Docker output that the agent wasn't reading.

### Pass 2: 0 alerts

The admin user list read with a stolen token and the KeePass database download. Clean paths, 200s, no errors. Nothing matched.

### Pass 3: 0 alerts

Zero alerts and zero application errors, because nothing errored. The only trace on the victim was fifteen ordinary access log lines.

## Why

You can't write a rule for data you never collected. The two most important events of the day, the token being used and the injection payload, weren't missed. They were never written down. The access log has no headers and no bodies.

So the detection surface was URLs and status codes. A signature ruleset over that reliably catches requests that look strange and requests that fail. It misses a valid credential used against paths that exist. Alerts end up tracking failure instead of impact.

## Run 2: tuned, replayed blind

Changes:
- A custom nginx log format with `auth_present`, a one-bit field for whether an Authorization header was sent. The token itself is never logged
- Juice Shop's Docker output ingested as JSON
- Custom rules for authenticated access to /ftp, sensitive files pulled from /ftp, authenticated access to /api/Users, 5xx bursts from one source, and exceptions or SQL errors in the app's own log. The exported ruleset is in [Experiment 02](../02-gunra-emulation/detections/), rules 100003 to 100008

Then the same three passes again. The attacking side wasn't told what changed.

| | Run 1 | Run 2 |
|---|---|---|
| Loud pass | 8 alerts (2 attack, 6 error codes) | 17 rows |
| Quiet pass | 0 | 5 rows, 3 unique events |
| Browser-faithful pass | 0 | 3 rows, 2 unique events |
| Admin user list read with stolen token | missed | caught, both passes |
| KeePass database download | missed | caught, both passes |
| **SQLi login that minted the admin token** | **missed** | **missed** |

What changed matters more than the count. Run 1's alerts were mostly error codes. Every custom alert in Run 2 names something that actually happened: a protected file fetched, an admin endpoint read with a token, a backend exception.

**Nothing fired on the browser framing.** Not the referer chains, not the `sec-fetch` headers, not the pacing. The emulation worked perfectly and it didn't matter, because the rules weren't looking at how the request was dressed. They were looking at what it asked for. You can make a request look like anything you want and it still has to ask for the file you came to steal.

**The SQLi stayed invisible.** Payload in a body that isn't logged, clean URL, 200, and because it succeeded there's no exception for the error rule to catch. Six passes, two configurations, zero detections. Closing that needs something that sees request bodies: a WAF, or body logging on login endpoints.

**Still uncovered:** the 67 KB challenge dump, and /rest/user/authentication-details, which got past the /api/Users rule because that rule names one path instead of a class.

**What tuning cost:** new false positives (a few 400 alerts that match no 400 I sent), and URL rules firing twice, once from nginx and once from the app log.

One more: rule 31516 (suspicious URL access) fired in Run 2 and not in Run 1. The attacker didn't change. The ruleset did. Keeping the ruleset current is a control on its own.

## What it shows

It's a home lab, the target is deliberately vulnerable, and Run 1 was a default install with no tuning, which nobody should run in production. So this isn't a benchmark of Wazuh. Wazuh did exactly what a signature ruleset over access logs can do, and with better data and a few rules it caught everything those rules covered.

What it does show: a default deployment gives you a dashboard with alerts on it, and those alerts can make you feel covered when the data underneath doesn't support it. Eight alerts looks like working monitoring. Six were the app throwing errors, and the breach happened in the silence.

The gap between those two states was a few rules and one more log source. Some events still have no log surface at all under the collection you've chosen, and the only way to find out which ones is to attack the thing yourself and compare what you did to what the dashboard noticed.

The same SQLi blind spot shows up again inside a full ransomware chain in [Experiment 02](../02-gunra-emulation/).

## Evidence

| File | What it is |
|---|---|
| [run_log.md](evidence/run_log.md) | Attacker ground truth for all three Run 1 passes, UTC. Token redacted |
| [nmap_full.txt](evidence/nmap_full.txt) | The full port scan |
| [sqli_login.redacted.json](evidence/sqli_login.redacted.json) | Response to the successful SQLi login. Token redacted |
| [traversal-single-encoded.txt](evidence/traversal-single-encoded.txt) | nginx 400 on the single-encoded traversal |
| [traversal-double-encoded.txt](evidence/traversal-double-encoded.txt) | App 403 on the double-encoded traversal, with the stack trace it leaked |
| [xss-search-response.json](evidence/xss-search-response.json) | Search response to the XSS probe. Empty result, nothing reflected |
| [acquisitions.md](evidence/acquisitions.md) | One of the files pulled from /ftp (Juice Shop's own sample file) |

Left out: the 67 KB challenges dump and the page fingerprint (both are just Juice Shop's own content), the ffuf output, and Run 2's raw logs.

## Rules referenced

| Rule | Meaning |
|---|---|
| 31101 | Web server 400 |
| 31104 | Common web attack (URL signature) |
| 31106 | Web attack returned code 200 (T1190) |
| 31120 / 31122 | Web server 500 |
| 31301 | Nginx error message |
| 31516 | Suspicious URL access |
| 510 | Rootcheck host-based anomaly |
| 2505 | Physical root login |
| 5501 | PAM session opened |
| 86003 | Docker error message |
