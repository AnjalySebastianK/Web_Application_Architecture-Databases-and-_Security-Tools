# 🔐 OWASP Top 10 (2025) — Web Application Security Risks

The OWASP Top 10 (2025) highlights the most critical security risks in modern web applications.  
This document provides **summaries, real-world impacts, prevention strategies, and case studies**.

---

## 📊 Detailed Table

| ID   | Risk                                | Summary                                                                 | Prevention / Mitigation                                                                 | Example / Case Study |
|------|-------------------------------------|-------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|----------------------|
| A01  | Broken Access Control               | Unauthorized users gain access to data/functions. Still the #1 risk.    | Enforce least privilege, role-based access, test authorization, deny by default.         | Facebook bug allowed private photo access (2019). |
| A02  | Security Misconfiguration           | Incorrect settings expose apps (e.g., open S3 buckets, default creds).  | Harden configs, automate security baselines, disable unused features, patch regularly.   | Capital One breach (2019) via misconfigured firewall. |
| A03  | Software Supply Chain Failures      | Compromised dependencies, build systems, or package repos.              | Verify dependencies, use SBOMs, signed packages, monitor CVEs, restrict external code.   | SolarWinds attack (2020) via compromised update. |
| A04  | Cryptographic Failures              | Weak/missing encryption exposes sensitive data.                         | Use TLS 1.3+, strong algorithms (AES, RSA), proper key rotation, avoid outdated ciphers. | Equifax breach (2017) partly due to poor crypto. |
| A05  | Injection                           | Malicious input alters queries/commands (SQLi, XSS, LDAPi).             | Use parameterized queries, input validation, output encoding, WAF protection.            | Sony Pictures hack (2014) via SQL injection. |
| A06  | Insecure Design                     | Flawed architecture/design leads to systemic weaknesses.                | Threat modeling, secure design reviews, defense-in-depth, principle of least privilege.  | Poor API design exposing sensitive endpoints. |
| A07  | Authentication Failures             | Weak login mechanisms allow account takeover.                           | MFA, strong password policies, secure session handling, rate limiting.                   | Twitter hack (2020) via weak employee authentication. |
| A08  | Software/Data Integrity Failures    | Unsigned code or tampered data leads to compromise.                      | Code signing, integrity checks, secure CI/CD pipelines, hash verification.               | CCleaner malware (2017) via tampered installer. |
| A09  | Security Logging & Alerting Failures| Lack of monitoring delays detection of attacks.                          | Centralized logging, SIEM integration, alerting thresholds, incident response plans.     | Target breach (2013) — alerts ignored for weeks. |
| A10  | Mishandling of Exceptional Conditions| Poor error handling leaks info or causes crashes.                        | Graceful error handling, avoid stack trace exposure, sanitize logs, test edge cases.     | Apps exposing DB errors via unhandled exceptions. |

---

## 🔑 Key Insights
- **New in 2025:**  
  - *Software Supply Chain Failures (A03)* → reflects dependency attacks.  
  - *Mishandling of Exceptional Conditions (A10)* → highlights poor error handling.  
- **Biggest riser:** *Security Misconfiguration (A02)* moved up due to cloud-native prevalence.  
- **Still dominant:** *Broken Access Control (A01)* remains the most exploited risk.  

---

## 🎯 Practical Takeaways
- **Developers** → adopt secure coding practices (parameterized queries, encryption).  
- **Organizations** → implement SBOMs, CI/CD security, and strong monitoring.  
- **Security teams** → proactive threat modeling and incident response readiness.  

---
