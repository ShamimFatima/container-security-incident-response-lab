# Container Security and Incident Response Lab

## Overview
A practical cybersecurity project demonstrating controlled attack simulation, network intrusion detection, host monitoring, incident containment and recovery using Docker.

## Environment
- Ubuntu 24.04 LTS
- Docker Engine and Docker Compose
- Suricata IDS
- Nmap
- Nikto
- Auditd
- Rkhunter
- tcpdump
- iptables

## Lab Architecture

| Target | Address | Application |
|---|---|---|
| DVWA | 172.30.0.10 | Vulnerable web application |
| Metasploitable2 | 172.30.0.20 | Vulnerable Linux services |
| OWASP Juice Shop | 172.30.0.30 | Vulnerable web application |

Network: 172.30.0.0/24

## Project Tasks
1. Docker lab deployment.
2. Network reconnaissance.
3. Web vulnerability assessment.
4. Controlled attack-pattern simulation.
5. Suricata IDS deployment and detection.
6. Host security monitoring using auditd.
7. Incident containment and recovery.
8. Evidence preservation and incident reporting.

## Detection Results
- 10 Juice Shop SQL injection-pattern alerts.
- 10 DVWA repeated-login activity alerts.
- 20 total Suricata alerts.

These are controlled traffic-pattern detections, not evidence of successful exploitation.

## Incident Response
- Identification: Nmap, Nikto and Suricata.
- Host monitoring: Auditd and Rkhunter.
- Containment: iptables DROP rules.
- Eradication: removal of test indicators.
- Recovery: container restart and HTTP verification.
- Evidence integrity: SHA-256 verification.

## Evidence
See `public-evidence/` for the incident report, reconnaissance reports, detection summary and recovery evidence.

## Security Notice
This project is intended for authorized cybersecurity education in an isolated Docker network. No external targets were tested.

## Learning Outcomes
- Practical network reconnaissance.
- IDS rule development.
- Security event investigation.
- Incident response lifecycle.
- Evidence integrity and documentation.
