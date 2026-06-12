# 🔐 Vulnerability Assessment Report
### Future Interns — Cyber Security Task 1 (2026)

---

## 🌐 Website Tested
**https://ginandjuice.shop/**

> A **deliberately vulnerable** web application created by **PortSwigger** (creators of Burp Suite) for ethical security testing and education. 100% legal to scan.
>
> ⚠️ Note: The originally assigned site `testphp.vulnweb.com` was **unreachable** during testing (ERR_CONNECTION_TIMED_OUT). This equivalent intentionally vulnerable site was used instead.

---

## 👤 Submitted By
- **Name:** [Your Full Name]
- **Internship:** Future Interns — Cyber Security Task 1
- **Date:** 12 June 2026

---

## 📋 Scope

| Item | Detail |
|---|---|
| Target URL | https://ginandjuice.shop/ |
| Assessment Type | Passive / Read-Only / Black Box |
| Test Date | 12 June 2026 |

### ✅ Allowed
- Public-facing pages only
- Passive scanning
- HTTP header analysis
- SSL/TLS checks
- Cookie inspection via DevTools

### ❌ Not Done
- No login bypass, no exploitation, no brute force, no DoS

---

## 🛠️ Tools Used

| Tool | Purpose | Result |
|---|---|---|
| SecurityHeaders.com | HTTP header analysis | **Grade D** |
| Qualys SSL Labs | SSL/TLS check | **Grade A-** |
| Chrome DevTools (Network tab) | Response headers | Missing headers confirmed |
| Chrome DevTools (Application tab) | Cookie security flags | Insecure cookies found |
| OWASP ZAP 2.17.0 | Automated passive scan | Multiple alerts found |

---

## 📊 Summary of Findings

| # | Vulnerability | Risk Level | Found By |
|---|---|---|---|
| 1 | Missing Strict-Transport-Security (HSTS) | 🔴 HIGH | SecurityHeaders.com |
| 2 | Missing Content-Security-Policy (CSP) | 🔴 HIGH | SecurityHeaders.com |
| 3 | Insecure Cookies — No HttpOnly or Secure flags | 🔴 HIGH | Chrome DevTools |
| 4 | Missing X-Content-Type-Options Header | 🟡 MEDIUM | SecurityHeaders.com |
| 5 | Missing Referrer-Policy Header | 🟡 MEDIUM | SecurityHeaders.com |
| 6 | Missing Permissions-Policy Header | 🟡 MEDIUM | SecurityHeaders.com |
| 7 | Set-Cookie without Cookie Prefix or SameSite | 🟡 MEDIUM | SecurityHeaders.com |
| 8 | SSL Grade A- due to missing HSTS | 🟡 MEDIUM | SSL Labs |
| 9 | Missing Cross-Origin Headers (COEP/COOP/CORP) | 🟢 LOW | SecurityHeaders.com |

---

## 🔍 Real Findings From Your Scans

### SecurityHeaders.com — Grade D
Scan Date: 12 Jun 2026 08:39:27 UTC

**5 Missing Headers (shown in RED):**
- `Strict-Transport-Security` — Must enforce HTTPS always
- `Content-Security-Policy` — Prevents XSS attacks
- `X-Content-Type-Options` — Stops MIME-sniffing
- `Referrer-Policy` — Controls referrer data leakage
- `Permissions-Policy` — Controls browser feature access

**1 Header Present (shown in GREEN):**
- `X-Frame-Options: SAMEORIGIN` ✅

**Raw Headers Confirmed:**
- HTTP/2 200
- `set-cookie: AWSALB` — No HttpOnly ❌
- `set-cookie: AWSALBCORS` — Secure+SameSite=None, no HttpOnly ❌
- `set-cookie: session` — Secure + HttpOnly ✅
- `x-frame-options: SAMEORIGIN` ✅
- `x-backend` header exposed (server info leakage)
- No Cookie Prefix on cookies ❌

---

### SSL Labs — Grade A-
Scan Date: 12 June 2026

| Server | IP | Grade |
|---|---|---|
| Server 1 | 34.249.203.140 (AWS eu-west-1) | **A-** |
| Server 2 | 34.246.169.176 (AWS eu-west-1) | **A-** |

**Reason for A- not A:** HSTS header missing.

---

### Chrome DevTools — Cookies (Application Tab)

| Cookie | HttpOnly | Secure | Risk |
|---|---|---|---|
| `_clck` | ❌ | ❌ | HIGH |
| `_fbp` | ❌ | ❌ | HIGH |
| `_ga` | ❌ | ❌ | HIGH |
| `_gcl_au` | ❌ | ❌ | HIGH |
| `AWSALB` | ❌ | ❌ | HIGH |
| `PHPSESSID` | ❌ | ✅ | MEDIUM |
| `AWSALBCORS` | ❌ | ✅ | MEDIUM |
| `session` | ✅ | ✅ | Secure ✅ |
| `TrackingId` | ✅ | ✅ | Secure ✅ |

---

### OWASP ZAP 2.17.0 — Automated Scan
- Target: https://ginandjuice.shop/
- Spider discovered: 230+ URLs
- Alerts found: 3+ (see screenshots for full list)

---

## 📸 Evidence Screenshots

| File | What It Shows |
|---|---|
| `01_securityheaders_scan.png` | Grade D + 5 missing headers |
| `01b_securityheaders_missinglist.png` | Detailed missing headers list |
| `01c_securityheaders_rawheaders.png` | Raw headers + cookie details |
| `02_ssllabs_result.png` | SSL Grade A- both servers |
| `03_owasp_zap_alerts.png` | ZAP scan alerts panel |
| `06_devtools_cookies.png` | Insecure cookie flags table |
| `07_devtools_headers.png` | Network tab response headers |

---

## 📄 Full Report
See: `Vulnerability_Assessment_Report.pdf`

---

## ⚠️ Disclaimer
Educational purposes only — Future Interns Cyber Security Task 1, June 2026.
Target is a deliberately vulnerable training site. No real data accessed or harmed.

---
`cybersecurity` `vapt` `owasp` `ethical-hacking` `security-headers` `future-interns` `portswigger`
