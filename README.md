# LIVE 5G Network Traffic Analysis

[![Tool: Wireshark](https://img.shields.io/badge/Tool-Wireshark-1679A7?logo=wireshark&logoColor=white)]()
[![Domain: Network Security](https://img.shields.io/badge/Domain-Network%20Security-orange)]()
[![Focus: PII Detection](https://img.shields.io/badge/Focus-PII%20Detection-red)]()
[![Project: Binghamton University](https://img.shields.io/badge/Project-Binghamton%20University-005B33)]()
[![License: Academic](https://img.shields.io/badge/License-Academic-blue)]()

> **CS 427/527 — Mobile System Security**  
> **School of Computing, Binghamton University**  
> **Author:** Sumit Nautiyal  
> **Instructor:** Dr. Guanhua Yan  
> *May 2025*

---

## Project Overview

The **LIVE 5G Network Traffic Analysis** project focuses on capturing and analyzing real network traffic on a 5 G cellular network to understand **security, privacy, and protocol behavior** in real-world environments.  
Using **Wireshark** and related packet-analysis tools, I examined data flows, DNS lookups, HTTP/JSON transmissions, TCP connections, and potential **PII exposure in plaintext**.  

The study highlights how everyday network traffic can inadvertently leak sensitive user information and provides actionable recommendations to mitigate such risks.

---

## Tools & Environment

| Category | Tools / Technologies |
|-----------|----------------------|
| **Packet Capture & Analysis** | Wireshark (v4.2+), mergecap |
| **Devices** | Windows Laptop · MacBook M2 · iPhone 13 |
| **Network** | LIVE5G – Binghamton University Campus |
| **Data Volume** | ~ 40 GB (1 month continuous capture) |
| **File Formats** | `.pcap`, `.pcapng`, merged captures |
| **Analysis OS** | Windows 11, macOS Sonoma |

---

## Methodology

### Data Collection Phase
- Captured traffic from three OS devices connected to **LIVE5G**.
- Used `mergecap` to consolidate multiple `.pcap` logs into a unified dataset.
- Focused on DNS, HTTP, and TCP traffic for comparative behavior across devices.

### DNS Packet Inspection
- Analyzed thousands of UDP DNS queries (e.g., YouTube, Amazon, Microsoft, Steam, Criteo).
- Observations:  
  - All lookups → legitimate CNAME chains.  
  - **No DNS tunneling**, anomalies, or rogue domains.  
  - **No PII** detected in DNS payloads.

### HTTP Traffic & JSON Logs
- Identified **unencrypted HTTP POST** requests containing sensitive data:  
  - Email address `(sxxxxxxxx@binghamton.edu)`  
  - Application and window titles (Brave Browser, Mozilla Firefox, WeMod App)
- Risk : exposure of user context and PII in plaintext logs.

### “Bad TCP” Packets & Large Transfers
- Observed flagged packets from `google.com` partial downloads and Chrome updates.  
- Determined these were **benign**: full TCP windows / partial captures, not errors.

### TCP Connection Closures & Sequence Analysis
- Reviewed FIN+ACK, RST patterns, sequence numbers, and window states.  
- All showed **normal teardown behavior** — no DoS or malware signatures.  
- “Bad TCP” frames stemmed from expected state changes and routine resets.

---

## Key Findings

| Category | Observation | Interpretation |
|-----------|--------------|----------------|
| **DNS Traffic** | Legitimate queries (Google, Amazon, Microsoft, Steam) | No rogue domains |
| **HTTP Traffic** | Unencrypted logs with email and app names | **PII risk – plaintext exposure **|
| **TCP Analysis** | FIN/ACK normal, RST alternate closures | Graceful termination behavior |
| **Anomalies** | “Bad TCP” frames due to window full or partial capture | Benign |
| **Overall Traffic** | No malware or malicious patterns found | Clean network environment |

---

## Security & Privacy Observations
- No malware or malicious DNS behavior.  
- Plaintext HTTP transmissions revealed sensitive metadata and PII.  
- VPN or HTTPS encryption absent in some applications.  
- “Bad TCP” frames are routine in high-bandwidth traffic (e.g., 5 G bursts).  

---

## Recommendations
- Use **HTTPS/TLS** for all logging and data transmission.  
- Minimize PII collection and mask sensitive user context in logs.  
- Conduct routine traffic audits to detect plaintext leaks.  
- Adopt automated packet-inspection alerts for unencrypted PII.  

---

## Repository Structure

```
LIVE5G-Network-Traffic-Analysis
│
├── README.md # Project documentation (this file)
├── captures/ # Sanitized Wireshark .pcap samples
├── screenshots/ # Key Wireshark screenshots (DNS, TCP, HTTP)
├── Live_5G_Traffic_Report.pdf # Full technical report (slides)
├── filters_reference.txt # Wireshark filters used in analysis
└── findings_summary.md # Condensed analysis & results

```
The full course report and the packet captures are not published. The report is coursework for CS 427/527, and the captures contain personal data from my own devices.

## Screenshots

- ![dns_packet_findings](screenshots/dns_packet_findings.png)
