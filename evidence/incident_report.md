# Incident Report – IR-001

## 1. Executive Summary
A controlled container security assessment was conducted against three deliberately vulnerable applications on an isolated Docker bridge network.

## 2. Environment
- Network: 172.30.0.0/24
- DVWA: 172.30.0.10
- Metasploitable2: 172.30.0.20
- OWASP Juice Shop: 172.30.0.30

## 3. Reconnaissance Findings
- Metasploitable2 exposed SSH on TCP 22 and Apache 2.2.8 on TCP 80.
- FTP TCP 21 was observed closed.
- DVWA exposed its login and setup pages.
- Juice Shop was accessible on TCP 3000.
- Nikto identified outdated software and information disclosure indicators.

## 4. Attack Simulation
- Ten SQL injection-pattern HTTP requests were sent to Juice Shop.
- Ten repeated login requests were sent to DVWA.
- No successful authentication bypass, credential compromise or database extraction is claimed.

## 5. Detection
Suricata generated:
- 10 LAB SQL injection pattern - Juice Shop search alerts.
- 10 LAB repeated login activity - DVWA alerts.
- Total: 20 alerts.

Packet capture and Suricata EVE JSON were preserved.

## 6. Host Monitoring
- Auditd monitoring rules were configured for /tmp, /etc/passwd and /etc/shadow.
- Docker system logs were collected.
- An Rkhunter scan report was saved.

## 7. Containment
iptables DROP rules were installed in DOCKER-USER for:
- TCP 21 to 172.30.0.20.
- TCP 6200 to 172.30.0.20.

Both rules were verified.

## 8. Eradication and Recovery
- Temporary test indicators were removed.
- All three containers were restarted.
- DVWA returned HTTP 302.
- Juice Shop returned HTTP 200.

## 9. Limitations
- No successful exploitation of Metasploitable2 was established.
- FTP was closed during reconnaissance.
- The IDS alerts represent controlled request-pattern detection, not proof of a successful attack.
- Recovery confirms application reachability, not a complete forensic clean-state certification.

## 10. Recommendations
- Upgrade legacy operating systems and services.
- Use parameterized database queries.
- Apply login rate limiting and account lockout policies.
- Harden HTTP security headers and cookies.
- Monitor authentication and network traffic continuously.
- Preserve and verify forensic evidence with cryptographic hashes.
