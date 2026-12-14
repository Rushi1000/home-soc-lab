# Attack scenarios

Each scenario: what I ran, what Security Onion detected, and how I investigated it.

## 1. Network reconnaissance and vulnerability scan (nmap)

**Attack (from Kali, 192.168.50.20):**
```
nmap --script=default,vuln -p 1-1000 192.168.50.10
```

The scan took about 22 seconds and found two open services on the Ubuntu victim: SSH (22) and Apache (80). The `vuln` scripts then threw dozens of known exploit payloads (SQL injection, PHP injection, path traversal, ColdFusion and Drupal probes) at the web server to check for weaknesses.

![nmap results on Kali](../screenshots/01-kali-nmap-results.png)

**Detection:** Security Onion raised **359 alerts across 28 rule groups, 344 of them critical/high**, all from Suricata.

![Security Onion alert overview](../screenshots/02-alerts-overview-359-alerts.jpg)

| Count | Alert | Severity |
|---|---|---|
| 201 | ET SCAN Nmap Scripting Engine User-Agent Detected | high |
| 104 | ET SCAN Possible Nmap User-Agent Observed | high |
| 12 | ET WEB_SERVER Possible XXE SYSTEM ENTITY in POST BODY | high |
| 5 | ET WEB_SERVER /etc/passwd Detected in URI | medium |
| 4 | ET WEB_SERVER ColdFusion administrator access | high |
| 2 | ET SCAN Potential SSH Scan OUTBOUND | medium |
| 1 | ET WEB_SERVER Possible SQL Injection SELECT FROM in HTTP Request Body | high |
| 1 | ET WEB_SPECIFIC_APPS Joomla 3.7.0 SQL Injection (CVE-2017-8917) | high |

![Alert detail list](../screenshots/03-alerts-detail-list.jpg)

**What gave it away:**
- The scripting engine announces itself: nmap's NSE sends an HTTP User-Agent containing "Nmap Scripting Engine". That one signature accounts for over half the alerts.
- The exploit probes match well-known attack patterns (`/etc/passwd` in a URL, SQL keywords in a request body, PHP config options in a URI) whether or not the target is actually vulnerable.
- One source IP touching hundreds of ports and URLs in seconds is an obvious scanning pattern even without signatures.

**Investigation:** _next: pivot from an alert to the Zeek connection logs and pull the PCAP_

**Defense:**
- Don't expose services that aren't needed. Only 22 and 80 were reachable, which limited what the scan could find.
- A host firewall (ufw) or a network ACL limiting who can reach SSH and HTTP.
- A WAF or reverse proxy in front of the web server would block many of these probe payloads.
- A real attacker would change the User-Agent and slow the scan down. Relying on the "Nmap" string alone isn't enough, so behavior-based detection (many ports or URLs from one source in a short window) matters.

## 2. SSH brute force (hydra)

**Attack (from Kali):**
```
hydra -l labuser -P /usr/share/wordlists/rockyou.txt ssh://192.168.50.10
```

**Detection:** _to fill in_

**Investigation:** _to fill in_

**Defense:** _to fill in_
