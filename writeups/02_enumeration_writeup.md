# Writeup 02 — Directory & File Enumeration
**Project: The Insider Threat**

---

## Objective

After recon established the tech stack and flagged `/config/` as interesting, the next step was systematically mapping the application's attack surface — discovering hidden paths, backup files, admin panels, and anything else accessible but not linked from the main navigation.

---

## What I Ran

### Gobuster — Directory Brute-Force

Gobuster with `common.txt` and file extension targeting:

```bash
gobuster dir \
 -u http://192.168.56.101 \
 -w /usr/share/wordlists/dirb/common.txt \
 -x php,txt,bak,conf,sql \
 -t 30 \
 -o gobuster_out.txt
```

The `-x` flag is important here — it appends each extension to every wordlist entry, so `config` becomes requests for `/config`, `/config.php`, `/config.bak`, `/config.txt`, `/config.sql` simultaneously. This is how backup files and config files get discovered even when they're not named obviously.

Results:

```
/config (Status: 301)
/config/config.inc.php (Status: 200) ← database credentials
/docs (Status: 301)
/login.php (Status: 200)
/phpinfo.php (Status: 200) ← full PHP config exposed
/setup.php (Status: 200)
/vulnerabilities (Status: 301)
/.htaccess (Status: 403) ← exists but restricted
```

---

### config.inc.php — Database Credentials in Plaintext

`/config/config.inc.php` returned HTTP 200 — no authentication, no restriction. Fetching it with curl:

```bash
curl -s http://192.168.56.101/config/config.inc.php
```

Returned:

```php
$_DVWA[ 'db_server' ] = '127.0.0.1';
$_DVWA[ 'db_database' ] = 'dvwa';
$_DVWA[ 'db_user' ] = 'dvwa';
$_DVWA[ 'db_password' ] = 'p@ssw0rd';
```

Full database credentials in plaintext from a public URL with no authentication required. This is the most common real-world misconfiguration I've seen documented in bug bounty reports — config files left in the web root that should live above it.

---

### phpinfo.php — Full Server Configuration Exposed

```bash
curl -s http://192.168.56.101/phpinfo.php | grep -E "PHP Version|DOCUMENT_ROOT|SERVER_ADDR"
```

Returned:
```
PHP Version 5.6.40
DOCUMENT_ROOT: /var/www/html
SERVER_ADDR: 192.168.56.101
```

phpinfo.php exposes the complete PHP runtime configuration including all loaded modules, environment variables, and filesystem paths. The document root path (`/var/www/html`) is useful for path traversal attempts. This file should never exist outside a local development machine.

---

### Understanding HTTP 403 Responses

`.htaccess` returned 403 — Forbidden. This is still a finding worth documenting. A 403 means the resource exists and the server knows about it, but access is currently being denied. Misconfigured access controls, backup copies of the file, or bypasses via encoding or case variation can sometimes expose it anyway. At minimum it confirms the path is real.

---

## Why Security Through Obscurity Fails

The core lesson from this phase: an unlisted URL is not a protected URL. The application has no links to `/config/config.inc.php` anywhere in its HTML, JavaScript, or sitemap. But it was world-readable. As long as a file exists under the web root and Apache can serve it, anyone with a wordlist finds it.

The fix is not to hide it better — the fix is to move it out of reach entirely.

---

## Fix

**Move config files above the web root:**
```bash
# Wrong — HTTP-accessible
/var/www/html/config/config.inc.php

# Right — not accessible via HTTP
/var/config/config.inc.php
```

**Disable directory listing:**
```apache
Options -Indexes
```

**Deny access to sensitive directories:**
```apache
# /var/www/html/config/.htaccess
<Files "*">
 Require all denied
</Files>
```

**Remove phpinfo.php:**
```bash
rm /var/www/html/phpinfo.php
```

---

_@kayShahbaaz (kayn0x)_