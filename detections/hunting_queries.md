# Detection & Hunting Queries

Kibana (KQL) queries built from behaviour seen on the honeypot. On a honeypot every hit is malicious, so the value is in the **pattern** — the same logic applies to real servers' auth and IDS logs.

> Field names follow T-Pot's Elastic mappings (`logstash-*` index). Adjust for your SIEM.

## 1. SSH / Telnet brute force
**ATT&CK:** T1110.001 Brute Force: Password Guessing
```kql
type : "Cowrie" and eventid : "cowrie.login.failed"
```
**Alert logic:** > 20 failed logins from one `src_ip` in 5 minutes.
**Observed:** 224,691 Cowrie attacks from 777 IPs; one IP (106.75.86.153) alone made 94,608.

## 2. Distributed brute force from one subnet
**ATT&CK:** T1110.001
```kql
type : "Cowrie" and src_ip : 109.160.32.0/24
```
**Alert logic:** many IPs from the same /24 or ASN each staying below a per-IP threshold.
**Observed:** 7+ IPs in 109.160.32.0/24 each made ~6,000 attempts — near-identical counts point to one coordinated botnet spreading load to avoid per-IP limits.

## 3. Successful login followed by commands
**ATT&CK:** T1078.001 Valid Accounts: Default Accounts
```kql
type : "Cowrie" and eventid : "cowrie.login.success"
```
Pivot on `session` to see what was run after login.

## 4. Post-login reconnaissance
**ATT&CK:** T1082 System Information Discovery
```kql
type : "Cowrie" and input : (*uname* or *nproc* or *cpuinfo* or *whoami*)
```
**Observed:** `uname -s -v -n -r -m` (67 times).

## 5. Honeypot / sandbox detection by bots
**ATT&CK:** T1497 Virtualization/Sandbox Evasion
```kql
type : "Cowrie" and input : *expr*
```
**Observed:** `expr 3 * 7` (88 times) — bots check that a real shell evaluates arithmetic before dropping a payload.

## 6. Payload download
**ATT&CK:** T1105 Ingress Tool Transfer
```kql
type : "Cowrie" and input : (*wget* or *curl* or *tftp*)
```

## 7. Known-bad source (threat intel match)
**ATT&CK:** T1595 Active Scanning
```kql
type : "Suricata" and alert.signature : "ET DROP Dshield Block Listed Source group 1"
```
**Observed:** 10,608 hits.

## 8. Port scanning
**ATT&CK:** T1046 Network Service Discovery
```kql
type : "Suricata" and alert.signature : *SCAN*
```
**Observed:** Nmap SYN scans (3,379) and RDP probes on non-standard ports (4,946).

## 9. Exploit attempts against known CVEs
**ATT&CK:** T1190 Exploit Public-Facing Application
```kql
type : "Suricata" and alert.cve_id : *
```
**Observed:** PHP-CGI (CVE-2024-4577, CVE-2012-1823), RealVNC (CVE-2006-2369), Ripple20 (CVE-2020-11899) and others.
