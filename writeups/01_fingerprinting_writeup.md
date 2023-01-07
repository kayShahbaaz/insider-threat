# Writeup 01 — Web Fingerprinting & Reconnaissance
**Project: The Insider Threat**

---

## Objective

Before touching any exploit or scan, the first step on any web app assessment is fingerprinting the target. The goal is simple: figure out what the server is running, what versions are exposed, and what security headers are missing. Everything in later phases flows from this intelligence.

---

## What I Ran

### Whatweb

Started with Whatweb for a quick technology profile:

```bash
whatweb http://192.168.56.101 -v
```

Came back with:
- **Apache 2.4.38** on Debian Linux
- **PHP 5.6.40**
- jQuery 1.10.2
- Cookies: `PHPSESSID`, `security`
- `X-Powered-By: PHP/5.6.40` in headers

The PHP version immediately stood out. PHP 5.6 hit end-of-life in — that means no security patches for over four years at the time of this test. Apache 2.4.38 also has a string of known CVEs. Both version numbers are openly disclosed in HTTP response headers, which gives an attacker a direct map to publicly documented vulnerabilities for those exact versions.

---

### Nikto

Next I ran Nikto for a deeper automated check against its vulnerability database:

```bash
nikto -h http://192.168.56.101 -output nikto_scan.txt
```

Key findings:
- `X-Frame-Options` header missing — clickjacking risk
- `X-XSS-Protection` header missing
- `X-Content-Type-Options` header missing
- `PHPSESSID` cookie created without `HTTPOnly` flag — JavaScript can read it, which matters in XSS chains
- `/config/` directory accessible — flagged for Gobuster follow-up
- `/phpinfo.php` accessible — full PHP configuration exposed

The missing HTTPOnly flag on the session cookie is worth calling out specifically. If there is any XSS on the application, that flag being absent means the session cookie can be stolen via JavaScript. The two vulnerabilities chain together into a complete session hijack.

---

### Manual Header Inspection — curl

After the automated tools, a quick manual check with curl to see exactly what the server returns:

```bash
curl -I http://192.168.56.101
```

Response headers confirmed:
```
Server: Apache/2.4.38 (Debian)
X-Powered-By: PHP/5.6.40
```

Both version strings plainly visible in every response. In production these should be suppressed entirely.

---

## Findings Summary

| Finding | Detail | Risk |
|---------|--------|------|
| PHP 5.6.40 disclosed | EOL since , unpatched | High |
| Apache 2.4.38 disclosed | Multiple known CVEs | Medium |
| X-Frame-Options missing | Clickjacking exposure | Low |
| HTTPOnly missing on session cookie | Cookie theft via XSS | Medium |
| /config/ accessible | Led to credential exposure in Phase 2 | Critical |
| /phpinfo.php accessible | Full PHP config exposed | High |

The `/config/` path was the most valuable recon find — it fed directly into Gobuster in the next phase and turned out to be the most critical exposure in the assessment.

---

## Fix

Version disclosure is a pure server configuration change:

```apache
# /etc/apache2/conf-enabled/security.conf
ServerTokens Prod
ServerSignature Off
```
```ini
# /etc/php/php.ini
expose_php = Off
```

Security headers in VirtualHost or .htaccess:

```apache
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-Content-Type-Options "nosniff"
Header always set X-XSS-Protection "1; mode=block"
Header always set Content-Security-Policy "default-src 'self'"
```

---

_@kayShahbaaz (kayn0x)_