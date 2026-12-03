# 🍯 honeypot-to-detection

> Deployed a **T-Pot** multi-honeypot on **Microsoft Azure**, exposed it to the internet for 3 days, captured **9.7 million+ logged events** from **21,000+ attacking IPs**, and turned the attacker behaviour into **MITRE ATT&CK mappings, IOCs and detection queries**.

![Cloud](https://img.shields.io/badge/cloud-Microsoft%20Azure-0078D4) ![Honeypot](https://img.shields.io/badge/honeypot-T--Pot%2024.04-E20074) ![SIEM](https://img.shields.io/badge/analysis-Elastic%20%2F%20Kibana-005571) ![IDS](https://img.shields.io/badge/IDS-Suricata-EF7D00) ![Focus](https://img.shields.io/badge/focus-Blue%20Team%20%2F%20SOC-1f6feb)

### 🎥 Live attack map (screen recording)

<!-- VIDEO PLACEHOLDER: when editing this file on GitHub, delete this comment and drag docs/media/attack-map-demo.mp4 here -->

*If the video doesn't play, [download it here](docs/media/attack-map-demo.mp4).*

![T-Pot Attack Map](docs/images/attack-map.png)

---

## 📊 Results at a glance

| Metric | Value |
|---|---|
| Collection window | 30 Oct 2026 – 02 Nov 2026 (~3 days) |
| Events stored in Elasticsearch | **9,786,934** (30.8 GB) |
| Suricata IDS events | **6,230,711** from **21,657** unique source IPs |
| SSH/Telnet attacks (Cowrie) | **224,691** from **777** unique source IPs |
| Attack rate at peak | ~6,900 hits/hour · ~75,000 hits/24 h |
| Distinct CVEs targeted | 10+ (incl. PHP-CGI, RealVNC, Ripple20) |

---

## Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Deployment](#deployment)
5. [Troubleshooting](#troubleshooting)
6. [Findings](#findings)
7. [MITRE ATT&CK Mapping](#mitre-attck-mapping)
8. [From Honeypot to Detection](#from-honeypot-to-detection)
9. [Global Context](#global-context-sicherheitstacho)
10. [Security Considerations](#security-considerations)
11. [Lessons Learned](#lessons-learned)
12. [Repository Structure](#repository-structure)
13. [References](#references)

---

## Overview
A honeypot is a deliberately exposed system that looks vulnerable, so **every connection to it is suspicious by definition**. In this project I deployed T-Pot, an open-source platform by Deutsche Telekom Security that runs 20+ honeypots and a network IDS in Docker, on an internet-facing Azure VM.

The goal was to work like a SOC analyst: observe how real attackers behave, separate attacker traffic from cloud-platform noise, map behaviour to **MITRE ATT&CK**, and turn it into **detections and IOCs** usable on production systems.

## Architecture
```
                   ┌──────────────────────── Microsoft Azure (South India) ────────────────────────┐
                   │                                                                               │
 Internet ───────► │  Network Security Group ──► Ubuntu 24.04 VM (Standard D4s v4, 16 GB RAM)      │
 attackers         │  (all ports open)             └─ T-Pot 24.04.0 (Docker)                       │
                   │                                   ├─ Cowrie, Dionaea, Ddospot, Sentrypeer …   │
                   │                                   ├─ Suricata (network IDS)                   │
                   │                                   └─ Elasticsearch ─► Kibana dashboards       │
                   │                                                                               │
 Analyst ────────► │  SSH :64295 (PuTTY)  ·  Web UI :64297 (HTTPS)                                 │
                   └───────────────────────────────────────────────────────────────────────────────┘
```

## Tech Stack
| Component | Purpose |
|---|---|
| **Microsoft Azure VM** | Cloud host: Ubuntu 24.04, Standard D4s v4, 16 GB RAM |
| **Azure Network Security Group** | Controls inbound exposure |
| **PuTTY** | SSH client for administration from Windows |
| **[T-Pot 24.04.0](https://github.com/telekom-security/tpotce)** | Multi-honeypot platform |
| **Cowrie** | SSH/Telnet honeypot: records credentials and attacker commands |
| **Dionaea / Ddospot / Sentrypeer** | SQL/SMB, DNS and SIP (VoIP) honeypots |
| **Suricata** | Network IDS: exploit signatures, CVEs, scans |
| **Elasticsearch 8.14 / Kibana** | Storage, dashboards, threat hunting |
| **Elasticvue** | Elasticsearch cluster monitoring |

## Deployment

### 1. Install PuTTY
![PuTTY download](docs/images/putty-download.png)

### 2. Create the Azure VM
| Setting | Value |
|---|---|
| Resource group | `RG-Honeypot` |
| Region | South India |
| Image | Ubuntu Server 24.04 LTS |
| Size | Standard D4s v4 (4 vCPU, 16 GB RAM) |

T-Pot's standard (Hive) install needs ~16 GB RAM; the Elastic Stack is unstable on smaller VMs.

![Azure VM overview](docs/images/azure-vm.png)

### 3. Configure the Network Security Group
All inbound ports were opened so attackers could reach every honeypot service.

![NSG rules](docs/images/nsg-rules.png)

| Port | Service after T-Pot install |
|---|---|
| 22 | **Cowrie** (fake SSH: attacker-facing) |
| 64295 | Real SSH for administration |
| 64297 | T-Pot Web UI over HTTPS |

### 4. Install T-Pot
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl
git clone https://github.com/telekom-security/tpotce
cd tpotce
./install.sh        # run as a normal user, choose the Standard / Hive install
sudo reboot
```

### 5. Access the Web UI
`https://<VM_PUBLIC_IP>:64297` → log in with the web user created during installation.

![T-Pot landing page](docs/images/tpot-landing.png)

Elasticsearch cluster health during collection (green, 9.78M docs, 30.8 GB):

![Elasticvue](docs/images/elasticvue-cluster.png)

## Troubleshooting
Real issues hit during this deployment:

| Symptom | Root cause | Fix |
|---|---|---|
| Web UI `ERR_CONNECTION_TIMED_OUT` on :64297 and PuTTY hangs on :64295 | College Wi-Fi blocks outbound high ports; the VM and NSG were fine | Connected from a mobile hotspot; confirmed with `Test-NetConnection <IP> -Port 64297` |
| PuTTY "Access denied" on port 22 after reboot, with the correct password | T-Pot moved real SSH to 64295; port 22 is now the **Cowrie honeypot** | Connected on port 64295 |
| Web UI unreachable at `http://<IP>:64297` | Web UI is HTTPS-only | Used `https://` and accepted the self-signed certificate |

> **Lesson:** logging into Cowrie on port 22 recorded my own password in the honeypot logs. I changed the VM password afterwards.

## Findings

### 1. SSH/Telnet brute force (Cowrie)
![Cowrie dashboard](docs/images/cowrie-dashboard.png)

- **224,691 attacks from 777 IPs**, overwhelmingly against SSH (port 22), with a smaller share on Telnet (23).
- Top source countries: **China, Bulgaria, United States, South Korea, Romania**.
- Most clients identified as `SSH-2.0-Go`, `libssh`, `paramiko` and `ZGrab`: **automated tooling, not humans**.

![Cowrie analysis](docs/images/cowrie-analysis.png)

**Credentials attackers tried**

| Top usernames | Top passwords |
|---|---|
| `root`, `admin`, `ubuntu`, `user`, `test`, `oracle`, `postgres`, `git`, `hadoop`, `jenkins`, `deploy`, `pi`, `azureuser`, `minecraft` | `123456`, `password`, `123`, `1234`, `12345678`, `123456789`, `admin`, `root`, `P@ssw0rd`, `qwerty`, `1qaz@WSX`, `Admin@123` |

Usernames target **default cloud and service accounts** (`azureuser`, `ubuntu`, `postgres`, `jenkins`, `hadoop`), so bots know they are hitting cloud VMs.

![Cowrie credentials and commands](docs/images/cowrie-credentials-commands.png)

**Top attackers**

| Source IP | Attacks | ASN |
|---|---|---|
| 106.75.86.153 | 94,608 | AS4808 China Unicom |
| 77.239.124.152 | 6,675 | |
| 109.160.32.177 | 6,007 | |
| 109.160.32.145 | 6,004 | |
| 109.160.32.169 | 6,001 | |

> 🔎 **Analyst note:** 7+ IPs in `109.160.32.0/24` each made **almost exactly ~6,000 attempts**. Identical volumes from one subnet indicate a **single coordinated botnet** spreading load across IPs to stay under per-IP rate limits. AS198364 (Banatsync Srl) accounted for **101,469** attacks in total.

**Commands run after "successful" login**

| Command | Count | Interpretation |
|---|---|---|
| `g&k\|zpkfq`, `za`, `zalee`, `&kES[M` | 138 / 138 / 138 / 69 | Obfuscated strings typical of **IoT/Telnet botnet** probes |
| `uname -s -v -n -r -m` | 67 | System reconnaissance before choosing a payload |
| `expr 3 * 7` | 88 | **Honeypot detection**: bot checks the shell really evaluates arithmetic |
| `shell` | 36 | Attempt to break out of restricted router CLIs |

### 2. Network IDS (Suricata)
![Suricata dashboard](docs/images/suricata-dashboard.png)

- **6,230,711 events from 21,657 unique IPs** and 1,499 unique TLS fingerprints (JA3).
- Most-targeted ports: **53 (DNS), 80, 22, 123 (NTP)**, consistent with DNS/NTP amplification abuse and web/SSH attacks.

**Top alert signatures (excluding TCP stream noise)**

| Signature | Count |
|---|---|
| ET INFO HTTP Request on Unusual Port Possibly Hostile | 11,186 |
| ET DROP Dshield Block Listed Source group 1 | 10,608 |
| ET SCAN MS Terminal Server Traffic on Non-standard Port | 4,946 |
| ET SCAN NMAP -sS window 1024 | 3,379 |
| ET DOS DNS Amplification Attack Inbound | 3,140 |

![Suricata signatures](docs/images/suricata-signatures.png)

**CVEs targeted**

| CVE | Hits | Target |
|---|---|---|
| [CVE-2002-0013](https://nvd.nist.gov/vuln/detail/CVE-2002-0013) | 525 | SNMPv1 request handling |
| [CVE-2020-11899](https://nvd.nist.gov/vuln/detail/CVE-2020-11899) | 108 | Treck TCP/IP stack (Ripple20) |
| [CVE-2006-2369](https://nvd.nist.gov/vuln/detail/CVE-2006-2369) | 107 | RealVNC authentication bypass |
| [CVE-2019-11500](https://nvd.nist.gov/vuln/detail/CVE-2019-11500) | 86 | Dovecot mail server |
| [CVE-2025-55182](https://nvd.nist.gov/vuln/detail/CVE-2025-55182) | 64 | React Server Components RCE |
| [CVE-2024-4577](https://nvd.nist.gov/vuln/detail/CVE-2024-4577) | 32 | PHP-CGI argument injection |
| [CVE-2012-1823](https://nvd.nist.gov/vuln/detail/CVE-2012-1823) | 16 | PHP-CGI query-string RCE |

Attackers mix **decade-old** and **recent** CVEs: automated scanners try everything, so unpatched legacy services stay at risk.

![Suricata ASN, IP and CVE](docs/images/suricata-asn-ip-cve.png)

### 3. Separating real attacks from noise
Not every top "source" was an attacker. Part of the analysis was filtering out:

| IP / indicator | What it actually is |
|---|---|
| `172.16.0.4` (1.86M events) | The honeypot's **own private IP**: its replies to attackers |
| `168.63.129.16` + `WALinuxAgent` user agent | **Azure platform** (WireServer / VM agent) traffic |
| `Hello from Palo Alto Networks`, `visionheight.com/scan` | Internet-wide **research scanners**, not targeted attacks |

![Suricata HTTP analysis](docs/images/suricata-http.png)

### Key observations
- Scanning and brute force start almost immediately after a public IP goes live; there is no quiet period.
- Nearly all traffic is **automated** (Go, libssh and paramiko clients; ZGrab scanners).
- Bots target **default cloud credentials** and actively try to **detect honeypots**.
- A large share of traffic comes from **hosting and cloud providers** (Alibaba, Google, Microsoft, DigitalOcean), i.e. compromised or rented servers rather than home users.

Full top-10 tables: [`data/summaries/`](data/summaries/)

## MITRE ATT&CK Mapping
| Observed behaviour | Tactic | Technique | ID |
|---|---|---|---|
| Nmap SYN scans, mass port scanning | Reconnaissance | Active Scanning | T1595 |
| RDP probes on non-standard ports | Discovery | Network Service Discovery | T1046 |
| SSH/Telnet password guessing | Credential Access | Brute Force: Password Guessing | T1110.001 |
| Logins with `root`/`admin`/`azureuser` defaults | Initial Access | Valid Accounts: Default Accounts | T1078.001 |
| PHP-CGI, RealVNC, React RSC exploit attempts | Initial Access | Exploit Public-Facing Application | T1190 |
| `uname -s -v -n -r -m` | Discovery | System Information Discovery | T1082 |
| `expr 3 * 7` shell check | Defense Evasion | Virtualization/Sandbox Evasion | T1497 |
| DNS amplification attempts | Impact | Network Denial of Service: Reflection Amplification | T1498.002 |

## From Honeypot to Detection
Each pattern seen on the honeypot is something a SOC should detect on real servers. Full queries with explanations: [`detections/hunting_queries.md`](detections/hunting_queries.md)

| Detection | Data source | Logic |
|---|---|---|
| SSH brute force | Cowrie / Linux auth logs | > 20 failed logins from one IP in 5 min |
| Distributed brute force | Auth logs | Many IPs from one /24 or ASN with similar volumes |
| Login → recon commands | Cowrie / auditd | `uname`, `cpuinfo` shortly after a new login |
| Honeypot-detection probes | Cowrie | `expr` arithmetic run interactively |
| Threat-intel match | Suricata | ET DROP DShield blocklist hits |
| Exploit attempts | Suricata | Alerts carrying a CVE ID |

**IOCs:** [`iocs/attacker_ips.txt`](iocs/attacker_ips.txt): top attacking IPs (honeypot and Azure platform IPs excluded).

## Global Context (Sicherheitstacho)
T-Pot shares anonymised data with Deutsche Telekom's community dashboard, [Sicherheitstacho](https://www.sicherheitstacho.eu/), which aggregates **all participating honeypots worldwide**. These screenshots are **global figures, not this honeypot's data**; they show the same patterns at internet scale.

| Global view (Nov 2026) | |
|---|---|
| ![Overview](docs/images/community/sicherheitstacho-overview.png) | ![By port](docs/images/community/sicherheitstacho-alerts-by-port.png) |
| ![By type](docs/images/community/sicherheitstacho-alerts-by-type.png) | ![By URL](docs/images/community/sicherheitstacho-alerts-by-url.png) |

Globally, port 22 (SSH) was again the most attacked, and web probes for `/.env` and `/.git/config` show attackers hunting for **leaked secrets and source code**.

## Security Considerations
- The honeypot held **no real data or credentials** and lived in an isolated resource group.
- Management ports (64294–64297) were exposed to the internet in this lab. In production they should be restricted to the analyst's IP.
- **No malware samples** are published in this repository.
- Azure subscription ID and private network details are redacted in screenshots.

## Lessons Learned
- **Know your ports:** after installation, port 22 belongs to the attacker-facing honeypot.
- **The network path matters:** campus networks can silently block high ports, so a timeout doesn't always mean the server is down.
- **Filter the noise first:** the top "attacker" was the honeypot itself; cloud-agent traffic must be excluded before analysis.
- **Volume ≠ threat:** a handful of IPs and ASNs generated most attacks, so blocking by ASN or subnet beats blocking single IPs.
- **Honeypots record everything,** including your own mistakes.

## Repository Structure
```
honeypot-to-detection/
├── README.md
├── docs/
│   ├── images/              # dashboard screenshots
│   │   └── community/       # global Sicherheitstacho screenshots
│   └── media/
│       └── attack-map-demo.mp4
├── data/summaries/          # top-10 tables (CSV) from Kibana
├── detections/
│   └── hunting_queries.md   # KQL hunting/detection queries + ATT&CK
└── iocs/
    └── attacker_ips.txt
```

## Future Work
- Convert hunting queries into **Sigma** rules and test them in **Microsoft Sentinel**
- Enrich attacker IPs with **AbuseIPDB / VirusTotal**
- Run the honeypot longer and compare attack trends week over week

## References
- [T-Pot (telekom-security/tpotce)](https://github.com/telekom-security/tpotce)
- [Cowrie](https://github.com/cowrie/cowrie) · [Suricata](https://suricata.io/)
- [Sicherheitstacho](https://www.sicherheitstacho.eu/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Azure Network Security Groups](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)

---
**Author:** Febia K Cerillo · [LinkedIn](ADD-YOUR-LINKEDIN-URL)

*This project was run in an isolated lab for defensive research and learning.*
