# Web Application Security Assessment — `zero.webappsecurity.com`

> **Note:** This case study is a sanitized portfolio summary of an **Exam Project** completed during the **RedLimit Cybersecurity Bootcamp (2026)**. All testing was conducted strictly against the intentionally vulnerable demo application `zero.webappsecurity.com`.

## 1. Engagement Overview
| Field | Details |
| :--- | :--- |
| **Target** | `http://zero.webappsecurity.com` (Banking Demo Application) |
| **Assessment Type** | Grey-Box Web Application Penetration Test |
| **Testing Window** | September 28 – October 1, 2026 |
| **Frameworks** | OWASP Top 10 (2021), OWASP Testing Guide, CVSS v3.1 |
| **Tools Used** | Burp Suite Community Edition, Browser DevTools |
| **Out of Scope** | Denial of Service (DoS), social engineering, physical testing |

---

## 2. Executive Summary
A grey-box assessment identified **9 open vulnerabilities**: **2 High**, **4 Medium**, and **3 Low**.

The highest risks involved **cleartext credential submission over HTTP** and **default/weak credentials** (`username:password`), enabling direct unauthorized account access. Additional risks included **unauthenticated access to administrative user data**, **Cross-Site Scripting (XSS)** on the admin currencies page, and **sensitive information disclosure** via publicly accessible log and configuration files.

### Severity Distribution
| Critical | High | Medium | Low | Info |
| :---: | :---: | :---: | :---: | :---: |
| 0 | **2** | **4** | **3** | 0 |

---

## 3. Summary of Findings & Triage Matrix

| # | Finding | OWASP Category | Severity | CVSS v3.1 | Affected Path |
| :-: | :--- | :--- | :---: | :---: | :--- |
| 1 | Cleartext Submission of Password | A02:2021 – Cryptographic Failures | **High** | 7.5 | `/login.html`, `/signin.html` |
| 2 | Default / Weak Credentials | A07:2021 – Identification & Auth Failures | **High** | 8.6 | `/login.html` |
| 3 | Broken Access Control – Credential Exposure | A01:2021 – Broken Access Control | **Medium** | 5.3 | `/admin/users.html` |
| 4 | Missing Security Headers | A05:2021 – Security Misconfiguration | **Low** | 3.1 | `/` |
| 5 | Cross-Site Scripting (XSS) | A03:2021 – Injection | **Medium** | 6.1 | `/admin/currencies.html` |
| 6 | Server Banner / Tech Info Disclosure | A05:2021 – Security Misconfiguration | **Low** | 3.1 | `/docs/` |
| 7 | Errors Log Information Disclosure | A05:2021 – Security Misconfiguration | **Medium** | 5.3 | `/errors/errors.log` |
| 8 | Readme Config File Info Disclosure | A05:2021 – Security Misconfiguration | **Medium** | 5.3 | `/readme.txt` |
| 9 | Debug Log Information Disclosure | A05:2021 – Security Misconfiguration | **Low** | 3.1 | `/debug.txt` |

---

## 4. Key Findings Breakdown & Remediation

### Finding 1 — Cleartext Submission of Password (High | CVSS 7.5)
- **Observation:** Login credentials are sent via unencrypted HTTP `POST /signin.html`, exposing `user_login` and `user_password` in plaintext traffic.
- **Remediation:** Enforce HTTPS across the application with HTTP→HTTPS redirects, enable **HSTS**, and mark session cookies with `Secure` and `HttpOnly`.

### Finding 2 — Default / Weak Credentials (High | CVSS 8.6)
- **Observation:** The application permits authentication using default credentials (`username` / `password`), granting access to banking features such as Account Summary, Transfer Funds, and Pay Bills.
- **Remediation:** Remove/disable default accounts before production, enforce strong password policies, implement account lockout, and consider MFA.

### Finding 3 — Broken Access Control: Credential Exposure (Medium | CVSS 5.3)
- **Observation:** Accessing `/admin/users.html` directly bypasses authentication/authorization and exposes usernames, plaintext passwords, and SSNs.
- **Remediation:** Enforce server-side **RBAC (deny by default)** on `/admin/` routes and store hashed passwords (`bcrypt` or `Argon2`) instead of plaintext.

### Finding 5 — Cross-Site Scripting / XSS (Medium | CVSS 6.1)
- **Observation:** Unsanitized input rendered in `/admin/currencies.html` executes arbitrary JavaScript (PoC: `"><img src=x onerror=alert('XSS');>`).
- **Remediation:** Apply context-aware output encoding, strict server-side input validation/sanitization, and deploy a restrictive **Content-Security-Policy (CSP)**.

### Findings 6–9 — Information Disclosure & Misconfiguration (Medium / Low)
- **Observations:** Publicly accessible `/errors/errors.log` (Java stack traces), `/readme.txt` (setup details & default credentials `admin`/`admin`, `user`/`user`), `/debug.txt` (transaction logs), `/docs/` (Apache Tomcat 7.0.70), and missing security headers (`CSP`, `X-Frame-Options`, `X-Content-Type-Options`).
- **Remediation:** Move logs outside web root, remove setup/docs files from production, disable debug mode, mask server banners, and add standard security headers.

---

## 5. Methodology & Next Steps
1. **Reconnaissance** → Attack surface and technology mapping.
2. **Scanning & Enumeration** → Endpoint and parameter discovery.
3. **Exploitation (Controlled PoC)** → Verification via Burp Suite and browser.
4. **Post-Exploitation & Analysis** → CVSS v3.1 risk scoring and impact triage.
5. **Reporting & Re-testing** → Actionable remediation roadmap prioritized from High → Medium → Low, followed by verification re-testing.