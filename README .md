# Vulnerability Assessment Report — avnieterp.in
**Cyber Security Task 1 (2026) | Future Interns**

---

## Website Tested

| Field | Details |
|-------|---------|
| **URL** | https://avnieterp.in |
| **Organization** | BeeS Software Solutions Pvt. Ltd. |
| **Application Type** | ERP Login Portal |
| **Technology Stack** | ASP.NET WebForms, Microsoft IIS 10.0 |
| **Date of Assessment** | March 15, 2026 |
| **Authorization** | Owner-authorized assessment |

---

## Scope

**Testing Type:** Passive vulnerability assessment (read-only — no active exploitation)

**In Scope:**
- Public-facing pages only
- HTTP response header analysis
- Cookie attribute inspection
- Client-side source code review (passive)
- Server information visible in HTTP responses

**Not Allowed / Out of Scope:**
- Login bypass or authentication attacks
- Exploitation of any vulnerability
- Brute force attacks
- Denial-of-Service (DoS)
- Any activity that can harm the website

---

## Tools Used

| Tool | Version | Purpose |
|------|---------|---------|
| **OWASP ZAP** | 2.17.0 | Passive vulnerability scanning & alert generation |
| **Browser DevTools** | — | HTTP header inspection & page source review |
| **Kali Linux** | 2025.3 | Assessment operating platform (VMware Workstation) |

---

## Findings Summary

OWASP ZAP identified **17 alerts** across the application:

| Risk Level | Count |
|-----------|-------|
| 🔴 HIGH | 2 |
| 🟠 MEDIUM | 7 |
| 🟡 LOW | 2 |
| 🔵 INFORMATIONAL | 6 |

### Full Findings Table

| ID | Vulnerability | Risk | CVE / CWE |
|----|--------------|------|-----------|
| F-01 | Absence of Anti-CSRF Tokens | 🔴 HIGH | CWE-352 |
| F-02 | CSP: Failure to Define Directive with No Fallback | 🔴 HIGH | CWE-693 |
| F-03 | CSP: Wildcard Directive (4 instances) | 🟠 MEDIUM | CWE-693 |
| F-04 | CSP: script-src includes 'unsafe-eval' | 🟠 MEDIUM | CWE-693 / CVE-2022-25858 |
| F-05 | CSP: script-src includes 'unsafe-inline' | 🟠 MEDIUM | CWE-693 |
| F-06 | CSP: style-src includes 'unsafe-inline' | 🟠 MEDIUM | CWE-693 |
| F-07 | Sub Resource Integrity Attribute Missing | 🟠 MEDIUM | CWE-829 |
| F-08 | Cookie Without Secure Flag | 🟠 MEDIUM | CWE-614 |
| F-09 | Cookie with SameSite=None Attribute | 🟠 MEDIUM | CWE-1275 |
| F-10 | Server Technology Disclosure via X-Powered-By | 🟡 LOW | CWE-200 |
| F-11 | ASP.NET Version Disclosure via X-AspNet-Version | 🟡 LOW | CWE-200 |
| F-12–17 | Informational Alerts (Cache, Timestamps, User-Agent) | 🔵 INFO | CWE-200 / CWE-524 |

---

## Repository Contents

```
├── README.md                        ← This file
├── VA_Report_avnieterp_ZAP.pdf      ← Vulnerability Assessment Report (PDF)
└── evidence/
    └── screenshots/                 ← ZAP scan screenshots & tool outputs
```

---

*Submitted as part of the Future Interns Cyber Security Internship Program 2026*
*🔗 [Future Interns](https://www.linkedin.com/company/future-interns)*
