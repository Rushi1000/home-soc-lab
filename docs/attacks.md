# Attack scenarios

Each scenario: what I ran, what Security Onion detected, and how I investigated it.

## 1. Network reconnaissance (nmap)

**Attack (from Kali):**
```
nmap -sV -sC 192.168.50.10
```

**Detection:** _alerts that fired, with screenshot_

**Investigation:** _Zeek conn logs, PCAP, what gave it away_

**Defense:** _what would stop or limit this_

## 2. SSH brute force (hydra)

**Attack (from Kali):**
```
hydra -l labuser -P /usr/share/wordlists/rockyou.txt ssh://192.168.50.10
```

**Detection:** _to fill in_

**Investigation:** _to fill in_

**Defense:** _to fill in_
