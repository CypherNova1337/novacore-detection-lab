# 01: Web detection coverage

Three attack passes against OWASP Juice Shop on Victim-01, run against a default Wazuh ruleset, then replayed blind against a tuned one.

Full data, rules and notes for this experiment are being added. Summary below.

## Passes

- **Loud:** full port scan, directory brute force, SQLi on the login, XSS probe, traversal attempts, KeePass database pulled from an exposed directory
- **Quiet:** 9 requests over 80 seconds, known paths and the stolen token only
- **Browser-faithful:** 15 requests over 62 seconds on keep-alive connections with real referers, `sec-fetch` headers and read delays

## Results

| | Run 1 (default) | Run 2 (4 custom rules + app logs) |
|---|---|---|
| Loud pass | 8 alerts, 6 of them error codes | 17 rows |
| Quiet pass | 0 | 5 rows, 3 unique events |
| Browser-faithful pass | 0 | 3 rows, 2 unique events |
| Admin user list read with stolen token | missed | caught both passes |
| KeePass database pulled | missed | caught both passes |
| SQLi login that minted the admin token | **missed** | **missed** |

- The failed XSS probe raised a T1190 alert. The SQLi that actually worked raised nothing.
- Default nginx logs don't record request headers or POST bodies, so the stolen token and the injection payload were never written down. You can't write a rule for data you never collected.
- The tuned rules caught the quiet and browser-faithful passes without looking at headers or timing at all. They matched what was requested, not how the request was dressed.
- The SQLi stayed invisible in all six passes. The payload is in an unlogged body, the URL is clean, the status is 200, and because it worked there's no error to catch.

The same SQLi blind spot shows up again inside the full chain in [Experiment 02](../02-gunra-emulation/).
