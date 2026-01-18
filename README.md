# 🔎 Live Lab: DNS Enumeration and Reconnaissance

## 📌 Overview
In this lab, I performed **DNS enumeration and reconnaissance** as part of a penetration testing engagement for a fictional client, **Structureality**. The goal was to identify weaknesses, exposure, and contextual intelligence related to **domain names and IP addresses** that could indicate attack infrastructure, misconfigurations, or reputational risk.

The lab focused on **open-source intelligence (OSINT)** and **DNS analysis**, using both **external research tools** and **local command-line utilities**. No exploitation was performed—this lab strictly covered **reconnaissance and intelligence gathering**, which is a critical early phase of penetration testing and threat hunting.

---

## 🎯 Objectives
- Perform **WHOIS reconnaissance** on a registered domain
- Research suspicious IP addresses using **RIR (ARIN/RIPE NCC)**
- Assess **IP reputation** using AbuseIPDB
- Conduct **DNS enumeration** using `nslookup`
- Identify authoritative DNS servers and email servers
- Validate findings using authoritative DNS responses
- Align reconnaissance activities with **CompTIA PenTest+** objectives

---

## 🖥️ Lab Environment

### Virtual Machine
| VM Name | Operating System | Purpose |
|------|------------------|--------|
| KALI | Kali Linux | DNS reconnaissance & analysis |

> ⚠️ Note: The lab environment does **not** provide direct internet access. All WHOIS, ARIN, AbuseIPDB, and IP geolocation research was performed using the **local host system’s browser**, not the VM.

---

## 🧭 Phase 1: Domain WHOIS Reconnaissance

### Target Domain
comptia.org

markdown
Copy code

### Tool Used
- Public WHOIS services (whois.com, ICANN lookup)

### Key Findings
- **Registrar:** Network Solutions  
- **Original Registration Year:** 1995  
- **Privacy Protection:** Enabled (PII redacted)  
- **Name Servers:**
  - `armando.ns.cloudflare.net`
  - `jade.ns.cloudflare.net`

### Security Insight
- Use of **Cloudflare DNS** indicates CDN protection and DDoS mitigation
- Privacy redaction limits exposure of organizational PII
- Long-standing domain age reduces likelihood of domain spoofing but does not eliminate phishing risk

---

## 🌍 Phase 2: IP Address Registration Research (ARIN / RIPE)

### Investigated IP
217.138.207.226

markdown
Copy code

### Registry Findings
- **Source Registry:** RIPE NCC
- **CIDR:** 217.138.207.0/24
- **Organization:** M247 Ltd (Europe)
- **Abuse Contact:** abuse@m247.com
- **Geolocation:** Paris, France

### Security Insight
- IP belongs to a legitimate ISP
- Suspicious activity likely originates from **customer infrastructure**, not the ISP itself
- IP location alone is **not attribution evidence** due to spoofing and proxy usage

---

## 🚨 Phase 3: IP Reputation Analysis (AbuseIPDB)

### Tool Used
- https://www.abuseipdb.com

### Reported Abuse Categories
- ✔ Phishing
- ✔ Email Spam
- ✔ Brute-Force
- ✔ Web App Attack
- ✔ Spoofing
- ✔ Fraud Orders
- ✔ Poor Hygiene

### Security Insight
- Abuse reports are **community-submitted**, not verified
- Indicates **repeated malicious usage patterns**
- Useful for **risk scoring**, not definitive attribution

---

## 🌐 Phase 4: DNS Reconnaissance with `nslookup`

### Default DNS Server
192.168.20.1

yaml
Copy code

### Authoritative DNS Discovery
```text
SOA Record:
Primary Authoritative Server: armando.ns.cloudflare.com
Contact Email: dns@cloudflare.com
Authoritative Server IP Resolution
text
Copy code
armando.ns.cloudflare.com → (Cloudflare-managed IP)
DNS Records Enumerated
A (IPv4)

NS (Name Servers)

SOA (Start of Authority)

MX (Mail Exchange)

CNAME (Aliases)

Key Discoveries
Email servers identified via MX records

sso.comptia.org resolved as a DNS alias

Switching to authoritative DNS servers returned authoritative responses, reducing cache interference

🛡️ Security & PenTest Relevance
This lab demonstrates how attackers and defenders alike:

Profile domains and infrastructure without authentication

Identify hosting providers and DNS protections

Assess reputational risk of IP addresses

Enumerate email and authentication-related DNS records

Build pre-attack intelligence for phishing, spoofing, or lateral movement

From a SOC / Threat Hunting perspective, these techniques are also used to:

Investigate phishing campaigns

Validate IOCs

Enrich alerts with infrastructure context

Support attribution and response decisions

📌 Key Takeaways
DNS and WHOIS data provide high-value intelligence with low noise

IP reputation services support risk-based decision making

Authoritative DNS queries are critical for accuracy

Legitimate infrastructure can still be abused by threat actors

Reconnaissance is foundational to both offense and defense

⚠️ Disclaimer
This lab was completed in a controlled, authorized training environment using a public domain (comptia.org) strictly for educational purposes. No systems were exploited, modified, or disrupted. All activities align with ethical penetration testing and defensive security practices.
