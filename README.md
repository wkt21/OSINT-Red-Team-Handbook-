# OSINT-Red-Team-Handbook-
OSINT GUIDE
<img width="504" height="757" alt="Screenshot 2026-06-17 at 7 08 32 AM" src="https://github.com/user-attachments/assets/192c0855-0001-4154-aec6-501f9e9a5bdb" />
# Introduction
 
This handbook establishes a disciplined, lawful framework for authorized red-team exercises in isolated SOC sandbox labs. It prioritizes passive reconnaissance, evidence validation, and defensible documentation over offensive tooling. Designed for wkt12.tech training, it builds detection engineering skills while maintaining ethical and legal accountability.
 
Core Principles:
•Hypothesis-driven pivots from verified identifiers
•Multi-source validation for all claims
•Complete chain-of-custody documentation
•No persistence, evasion, or production impact
 
Rules of Engagement Scope:
https://wkt12 subdomains + sandbox VMs only  
Data: Synthetic/anonymized test data  
Exclusions: Production systems, third-party service.
Required:
 
● Lab Authorization Form Signed:
● Scope Document:
● Data Sanitization Complete:
● Cleanup Protocol Verified:
 
Violations end the exercise immediately.
 
Lab Topology
 
┌──────────────────┐
│   Attack VM (Kali)   ──▶                                                  
|            Web App Target          │
│  • Nmap, ZAP                       │  
│  • Apache/Nginx                    |
│  • Recon-ng                          │  
│  • Test Endpoints                  │            └──────────┬───────
                        ┌────────▼────────┐
                           
│ Log Collector                       │
                           
│ • ELK/Splunk                       │
                           └─────────────────┘
 
Isolation Requirements:
•​VLAN/firewall segmentation
•​No default routes to production
•​Synthetic data only
•​Daily snapshots.[linkedin +1]
---
Recon Checklist
Run only on authorized targets:
 
# 1. Host Discovery
nmap -sn 192.168.56.0/24
 
# 2. Service Enumeration  
nmap -sV -sC -p- 192.168.56.101
 
# 3. Web Fingerprinting
whatweb https://your-target.example
 
# 4. Public OSINT
theHarvester -d yourdomain.example -b all -f recon.xml
 
Log all output:
 /lab_evidence/recon/$(date +%Y%m%d_%H%M%S)/
 
 
 
 
Web Assessment Passive-first approach:
# Server exposure
# Server exposure
 
nikto -h https://your-target.example -o nikto.json
# ZAP Passive Scan
zaproxy --daemon --port 8080
# Proxy browser traffic → Generate report
 
 
 
 
# Focus Areas:
•Exposed directories (/admin, /test)
•Missing security headers
•Framework fingerprints
•Default credentials (test accounts only).
 
