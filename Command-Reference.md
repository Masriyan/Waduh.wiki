# Command Reference

Complete reference for all WADUH command-line options, parameters, and usage patterns.

---

## Table of Contents

1. [Command Syntax](#command-syntax)
2. [Basic Options](#basic-options)
3. [Scan Modes](#scan-modes)
4. [Advanced Testing](#advanced-testing)
5. [Integration Options](#integration-options)
6. [Export Options](#export-options)
7. [Additional Scans](#additional-scans)
8. [Multi-Target Options](#multi-target-options)
9. [Output Options](#output-options)
10. [Quick Reference Tables](#quick-reference-tables)
11. [Command Examples](#command-examples)
12. [Environment Variables](#environment-variables)

---

## Command Syntax

### Basic Syntax

```bash
python waduh_v3.py [OPTIONS]
```

### Common Patterns

```bash
# Interactive mode
python waduh_v3.py

# Single target scan
python waduh_v3.py -u <URL>

# Deep scan with options
python waduh_v3.py -u <URL> --deep [OPTIONS]

# Advanced scan
python waduh_v3.py -u <URL> --advanced [OPTIONS]

# Multi-target scan
python waduh_v3.py --target-list <FILE> [OPTIONS]
```

---

## Basic Options

### `-u, --url <URL>`

**Specify target URL**

```bash
# Basic usage
python waduh_v3.py -u https://target.com

# With http
python waduh_v3.py -u http://target.com

# With port
python waduh_v3.py -u https://target.com:8443

# With path
python waduh_v3.py -u https://target.com/blog
```

**Notes:**
- URL scheme (http/https) is required
- Trailing slash is automatically removed
- If no scheme provided, defaults to http://

---

### `-v, --verbose`

**Enable verbose output**

```bash
python waduh_v3.py -u https://target.com -v
```

**Output changes:**
- Shows debug messages
- Displays all HTTP requests
- Shows detailed test results
- Includes timing information

**Use when:**
- Troubleshooting issues
- Understanding scan process
- Debugging false negatives

---

### `-q, --quiet`

**Minimal output mode**

```bash
python waduh_v3.py -u https://target.com -q
```

**Output changes:**
- Only critical messages shown
- No progress indicators
- Minimal status updates
- Good for automation

**Use when:**
- Running in CI/CD
- Scripting/automation
- Only interested in results

---

### `-r, --rate-limit <SECONDS>`

**Delay between requests**

```bash
# Default (0.5 seconds)
python waduh_v3.py -u https://target.com

# Conservative (2 seconds)
python waduh_v3.py -u https://target.com -r 2.0

# Aggressive (0.1 seconds)
python waduh_v3.py -u https://target.com -r 0.1

# Very slow (5 seconds - stealth mode)
python waduh_v3.py -u https://target.com -r 5.0
```

**Guidelines:**

| Environment | Recommended | Reason |
|-------------|-------------|--------|
| Production | 1.5 - 2.0s | Avoid DoS, IDS detection |
| Staging | 0.5 - 1.0s | Balance speed & safety |
| Local/Dev | 0.1 - 0.3s | Maximum speed |
| Red Team | 3.0 - 5.0s | Stealth operations |

---

### `-o, --output <DIRECTORY>`

**Output directory for reports**

```bash
# Relative path
python waduh_v3.py -u https://target.com -o ./scan_results

# Absolute path
python waduh_v3.py -u https://target.com -o /home/user/scans

# Create nested directories
python waduh_v3.py -u https://target.com -o ./scans/$(date +%Y-%m-%d)
```

**Default:** Current directory (.)

**Created files:**
```
output_directory/
├── waduh_target_full_report_[timestamp].json
├── waduh_target_endpoints_[timestamp].json
├── waduh_target_endpoints_[timestamp].txt
└── waduh_target_exploitation_guide_[timestamp].txt
```

---

### `--verify-ssl`

**Verify SSL certificates**

```bash
# Skip SSL verification (default)
python waduh_v3.py -u https://target.com

# Verify SSL certificates
python waduh_v3.py -u https://target.com --verify-ssl
```

**Default behavior:** SSL verification disabled for testing environments

**Use `--verify-ssl` when:**
- Testing production sites
- SSL validation is required
- Certificate chain must be verified

**Skip verification for:**
- Self-signed certificates
- Internal testing environments
- Development servers

---

### `--no-color`

**Disable colored output**

```bash
python waduh_v3.py -u https://target.com --no-color
```

**Use when:**
- Output redirected to file
- Terminal doesn't support colors
- Log parsing required
- CI/CD environments

---

## Scan Modes

### `-d, --deep`

**Enable deep scan mode**

```bash
python waduh_v3.py -u https://target.com --deep
```

**Additional checks performed:**

```
┌─────────────────────────────────────────┐
│  Basic Scan             Deep Scan        │
├─────────────────────────────────────────┤
│  ✓ Version detect      ✓ All basic      │
│  ✓ Plugin enum         ✓ Version checks │
│  ✓ Theme enum          ✓ readme.txt     │
│  ✓ Security headers    ✓ User enum (3)  │
│  ✓ Common files        ✓ XMLRPC tests   │
│  ✓ REST API basic      ✓ DB errors      │
│                        ✓ Dir listing    │
│                        ✓ Backups (50+)  │
│                        ✓ WPScan lookup  │
│                        ✓ robots.txt     │
│                        ✓ sitemap.xml    │
└─────────────────────────────────────────┘
```

**Time impact:** 3-5x longer than basic scan

---

### `--advanced`

**Enable ALL advanced tests**

```bash
python waduh_v3.py -u https://target.com --advanced
```

**Equivalent to:**
```bash
python waduh_v3.py -u https://target.com \
  --test-xxe \
  --test-ssrf \
  --test-sqli \
  --test-auth \
  --test-csrf \
  --test-jwt \
  --test-ssti \
  --test-deserial \
  --test-traversal \
  --test-cmdi \
  --test-upload
```

**Tests enabled:**
- ✅ XML External Entity (XXE)
- ✅ Server-Side Request Forgery (SSRF)
- ✅ SQL Injection (all types)
- ✅ Authentication bypass
- ✅ CSRF protection analysis
- ✅ JWT token security
- ✅ Server-Side Template Injection
- ✅ Deserialization vulnerabilities
- ✅ Path traversal / LFI
- ✅ OS command injection
- ✅ File upload security

**Time impact:** 5-10x longer than basic scan

---

## Advanced Testing

### Individual Test Flags

#### `--test-xxe`

**Test for XML External Entity injection**

```bash
python waduh_v3.py -u https://target.com --test-xxe
```

**Targets:**
- XML-RPC endpoint
- XML import/export
- RSS feed parsing
- Any XML-accepting endpoint

**Payloads tested:**
- File read (`file:///etc/passwd`)
- PHP wrappers
- External DTD

---

#### `--test-ssrf`

**Test for Server-Side Request Forgery**

```bash
python waduh_v3.py -u https://target.com --test-ssrf
```

**Targets:**
- URL parameters
- Image fetch URLs
- Webhook configurations
- Proxy settings

**Tests:**
- Internal network (`http://localhost`, `http://127.0.0.1`)
- Cloud metadata (`http://169.254.169.254`)
- File system (`file:///etc/passwd`)

---

#### `--test-sqli`

**Advanced SQL injection testing**

```bash
python waduh_v3.py -u https://target.com --test-sqli
```

**Techniques:**
1. **Time-based blind** - `SLEEP()` injection
2. **Error-based** - SQL error triggering
3. **Union-based** - `UNION SELECT` queries

**Coverage:**
- GET parameters
- POST data
- REST API endpoints
- Cookie values

---

#### `--test-auth`

**Test authentication bypass techniques**

```bash
python waduh_v3.py -u https://target.com --test-auth
```

**Tests:**
- SQL injection in login
- Session fixation
- JWT manipulation
- Password reset flaws
- OAuth misconfigurations

---

#### `--test-csrf`

**Analyze CSRF protection**

```bash
python waduh_v3.py -u https://target.com --test-csrf
```

**Checks:**
- CSRF tokens in forms
- SameSite cookie attribute
- Referer header validation
- State-changing GET requests

---

#### `--test-jwt`

**Test JWT token security**

```bash
python waduh_v3.py -u https://target.com --test-jwt
```

**Tests:**
- None algorithm bypass
- Weak secret brute force
- Missing expiration
- Signature verification bypass

---

#### `--test-ssti`

**Test for Server-Side Template Injection**

```bash
python waduh_v3.py -u https://target.com --test-ssti
```

**Payloads:**
- Twig: `{{7*7}}`
- Jinja2: `{{7*'7'}}`
- Smarty: `{7*7}`

**Targets:**
- Template rendering
- Email templates
- PDF generation
- Report generation

---

#### `--test-deserial`

**Test for insecure deserialization**

```bash
python waduh_v3.py -u https://target.com --test-deserial
```

**Tests:**
- PHP object injection
- Serialized data in cookies
- Unserialize() vulnerabilities

---

#### `--test-traversal`

**Test for path traversal / LFI**

```bash
python waduh_v3.py -u https://target.com --test-traversal
```

**Payloads:**
- `../../etc/passwd`
- `....//....//etc/passwd`
- URL-encoded variants
- Windows paths

---

#### `--test-cmdi`

**Test for OS command injection**

```bash
python waduh_v3.py -u https://target.com --test-cmdi
```

**Payloads:**
- `; whoami`
- `&& whoami`
- `| whoami`
- `$(whoami)`

---

#### `--test-upload`

**Analyze file upload security**

```bash
python waduh_v3.py -u https://target.com --test-upload
```

**Tests:**
- File type validation
- Extension blacklist bypass
- MIME type validation
- Size restrictions

---

## Integration Options

### `--wpscan-token <TOKEN>`

**WPScan API token for vulnerability database**

```bash
# Direct token
python waduh_v3.py -u https://target.com --wpscan-token YOUR_TOKEN

# From environment variable (recommended)
export WPSCAN_API_TOKEN="your-token"
python waduh_v3.py -u https://target.com
```

**Benefits:**
- 50,000+ plugin/theme vulnerabilities
- WordPress core CVE lookup
- Daily updated database
- Real-time vulnerability checks

**Get token:** https://wpscan.com/api (Free tier available)

---

### `--webhook <URL>`

**Webhook for notifications**

```bash
# Slack
python waduh_v3.py -u https://target.com \
  --webhook https://hooks.slack.com/services/YOUR/WEBHOOK/URL

# Discord
python waduh_v3.py -u https://target.com \
  --webhook https://discord.com/api/webhooks/123/abc

# Microsoft Teams
python waduh_v3.py -u https://target.com \
  --webhook https://outlook.office.com/webhook/xxx

# Custom endpoint
python waduh_v3.py -u https://target.com \
  --webhook https://your-server.com/webhook
```

**Notification triggers:**
- Critical vulnerabilities found
- High severity issues
- Scan completion
- Errors during scan

---

### `--compare-with <FILE>`

**Compare with previous scan**

```bash
# First scan (baseline)
python waduh_v3.py -u https://target.com -o ./baseline

# Later scan (comparison)
python waduh_v3.py -u https://target.com \
  --compare-with ./baseline/waduh_target_full_report_*.json \
  -o ./current
```

**Output shows:**
- New vulnerabilities
- Fixed issues
- Changed components
- Security score delta

---

### `--cvss-scoring`

**Calculate CVSS v3.1 scores**

```bash
python waduh_v3.py -u https://target.com --cvss-scoring
```

**Adds to reports:**
- CVSS base score (0.0-10.0)
- CVSS vector string
- Severity rating
- Exploitability metrics

**Example output:**
```
[!] SQL Injection
    CVSS: 9.1 (CRITICAL)
    Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H
```

---

## Export Options

### `--export-metasploit`

**Generate Metasploit resource file**

```bash
python waduh_v3.py -u https://target.com --export-metasploit
```

**Output:** `waduh_target_metasploit_[timestamp].rc`

**Contains:**
- Exploit modules
- Auxiliary scanners
- Configured payloads
- Target information

---

### `--export-sqlmap`

**Generate SQLMap commands**

```bash
python waduh_v3.py -u https://target.com --export-sqlmap
```

**Output:** `waduh_target_sqlmap_[timestamp].txt`

**Contains:**
- Ready-to-run commands
- All detected injection points
- Suggested parameters
- Database enumeration commands

---

### `--export-nuclei`

**Generate Nuclei YAML templates**

```bash
python waduh_v3.py -u https://target.com --export-nuclei
```

**Output:** `waduh_target_nuclei_[timestamp].yaml`

**Contains:**
- Custom vulnerability templates
- HTTP request definitions
- Matchers and extractors
- Severity classifications

---

### `--export-burp`

**Generate Burp Suite XML**

```bash
python waduh_v3.py -u https://target.com --export-burp
```

**Output:** `waduh_target_burp_[timestamp].xml`

**Import in Burp:**
1. Target → Right-click
2. Import scan results
3. Select XML file

---

### `--export-zap`

**Generate OWASP ZAP session**

```bash
python waduh_v3.py -u https://target.com --export-zap
```

**Output:** `waduh_target_zap_[timestamp].xml`

**Usage:**
```bash
zap.sh -session waduh_target_zap_*.xml
```

---

### `--generate-pocs`

**Generate Python PoC scripts**

```bash
python waduh_v3.py -u https://target.com --generate-pocs
```

**Output:** `poc_[vulnerability]_[timestamp].py`

**Generated for:**
- SQL injection
- XXE
- SSRF
- Command injection
- Other exploitable vulnerabilities

---

### `--generate-wordlist`

**Create custom wordlist**

```bash
python waduh_v3.py -u https://target.com --generate-wordlist
```

**Output:** `waduh_target_wordlist_[timestamp].txt`

**Contains:**
- Plugin names
- Theme names
- Endpoint paths
- Usernames
- Custom keywords from site

---

## Additional Scans

### `--scan-secrets`

**Scan for exposed API keys and secrets**

```bash
python waduh_v3.py -u https://target.com --scan-secrets
```

**Detects:**
- AWS keys
- Google API keys
- Stripe keys
- GitHub tokens
- Slack tokens
- Private keys
- Database credentials

---

### `--scan-cors`

**Test CORS misconfigurations**

```bash
python waduh_v3.py -u https://target.com --scan-cors
```

**Checks:**
- Wildcard origin (*)
- Null origin
- Reflected origin
- Credentials with wildcard

---

### `--scan-cookies`

**Analyze cookie security**

```bash
python waduh_v3.py -u https://target.com --scan-cookies
```

**Verifies:**
- HttpOnly attribute
- Secure attribute
- SameSite attribute
- Cookie expiration

---

### `--scan-ssl`

**Analyze SSL/TLS configuration**

```bash
python waduh_v3.py -u https://target.com --scan-ssl
```

**Tests:**
- Certificate validity
- Cipher suites
- Protocol versions
- Certificate chain

---

### `--scan-graphql`

**Test GraphQL endpoints**

```bash
python waduh_v3.py -u https://target.com --scan-graphql
```

**Tests:**
- Introspection enabled
- Query depth limit
- Rate limiting
- Authentication

---

### `--enhanced-backups`

**Enhanced backup file fuzzing**

```bash
python waduh_v3.py -u https://target.com --enhanced-backups
```

**Tests 50+ patterns:**
```
wp-config.php.bak
wp-config.php.backup
wp-config.php.old
wp-config.php.save
database.sql
database.sql.gz
backup_*.sql
... (47+ more)
```

---

### `--scan-subdomains`

**Enumerate WordPress subdomains**

```bash
python waduh_v3.py -u https://target.com --scan-subdomains
```

**Discovers:**
- Common WordPress subdomains
- Multi-site installations
- Staging environments

---

## Multi-Target Options

### `--target-list <FILE>`

**File with target URLs**

```bash
# Create target list
cat > targets.txt <<EOF
https://site1.com
https://site2.com
https://site3.com
EOF

# Scan all targets
python waduh_v3.py --target-list targets.txt
```

**File format:**
- One URL per line
- Comments allowed (#)
- Blank lines ignored

---

### `--parallel <NUMBER>`

**Number of parallel scans**

```bash
# Scan 5 targets simultaneously
python waduh_v3.py --target-list targets.txt --parallel 5

# Default is 3
python waduh_v3.py --target-list targets.txt
```

**Guidelines:**

| Targets | Recommended | Max |
|---------|-------------|-----|
| 1-10 | 3 | 5 |
| 10-50 | 5 | 10 |
| 50-100 | 10 | 15 |
| 100+ | 15 | 20 |

**Resource usage:** Each parallel scan uses ~50-100MB RAM

---

## Output Options

### Verbosity Levels

```bash
# Silent (errors only)
python waduh_v3.py -u https://target.com -q

# Normal (default)
python waduh_v3.py -u https://target.com

# Verbose (debug info)
python waduh_v3.py -u https://target.com -v
```

### Output Redirection

```bash
# Save output to file
python waduh_v3.py -u https://target.com > scan.log

# Save output and errors
python waduh_v3.py -u https://target.com 2>&1 | tee scan.log

# Only errors
python waduh_v3.py -u https://target.com 2> errors.log
```

---

## Quick Reference Tables

### Scan Comparison

| Scan Type | Time | Vulnerabilities | Use Case |
|-----------|------|-----------------|----------|
| Basic | 2-3 min | ~20 checks | Quick assessment |
| Deep | 10-15 min | ~50 checks | Comprehensive audit |
| Advanced | 20-30 min | 100+ checks | Penetration test |

### Export Formats

| Format | Flag | Time to Generate | Use With |
|--------|------|------------------|----------|
| Metasploit | `--export-metasploit` | < 1 min | msfconsole |
| SQLMap | `--export-sqlmap` | < 1 min | sqlmap |
| Nuclei | `--export-nuclei` | < 1 min | nuclei |
| Burp | `--export-burp` | < 1 min | Burp Suite |
| ZAP | `--export-zap` | < 1 min | OWASP ZAP |
| PoCs | `--generate-pocs` | 1-2 min | Python 3 |

### Rate Limiting Guide

| Environment | Rate Limit | Scan Time Impact |
|-------------|------------|------------------|
| Production | 1.5-2.0s | 3-4x slower |
| Staging | 0.5-1.0s | Normal |
| Development | 0.1-0.3s | Fastest |
| Stealth | 3.0-5.0s | 6-10x slower |

---

## Command Examples

### Beginner Examples

```bash
# 1. First scan ever
python waduh_v3.py -u https://target.com

# 2. Basic scan with output directory
python waduh_v3.py -u https://target.com -o ./my_first_scan

# 3. Scan with WPScan API
python waduh_v3.py -u https://target.com --wpscan-token YOUR_TOKEN
```

### Intermediate Examples

```bash
# 4. Deep scan with verbose output
python waduh_v3.py -u https://target.com --deep -v

# 5. Scan with Metasploit export
python waduh_v3.py -u https://target.com --deep --export-metasploit

# 6. Multiple exports
python waduh_v3.py -u https://target.com \
  --export-metasploit \
  --export-sqlmap \
  --generate-pocs
```

### Advanced Examples

```bash
# 7. Complete security audit
python waduh_v3.py -u https://target.com \
  --deep \
  --advanced \
  --wpscan-token YOUR_TOKEN \
  --cvss-scoring \
  --export-metasploit \
  --export-nuclei \
  --generate-pocs \
  -o ./complete_audit \
  -v

# 8. Bug bounty hunting
python waduh_v3.py -u https://target.com \
  --test-xxe \
  --test-ssrf \
  --test-sqli \
  --scan-secrets \
  --webhook https://hooks.slack.com/your/webhook \
  --generate-pocs

# 9. Red team stealth scan
python waduh_v3.py -u https://target.com \
  --advanced \
  --scan-subdomains \
  -r 3.0 \
  -q \
  -o ./red_team_op

# 10. Multi-target assessment
python waduh_v3.py \
  --target-list targets.txt \
  --parallel 5 \
  --deep \
  --wpscan-token YOUR_TOKEN \
  -o ./mass_scan

# 11. CI/CD security gate
python waduh_v3.py -u https://staging.company.com \
  --deep \
  --cvss-scoring \
  --webhook https://teams.webhook \
  -q

# 12. Comparison scan
python waduh_v3.py -u https://target.com \
  --compare-with ./last_month/waduh_target_*.json \
  --deep \
  -o ./this_month
```

---

## Environment Variables

### `WPSCAN_API_TOKEN`

**Set WPScan API token**

```bash
# Linux/macOS
export WPSCAN_API_TOKEN="your-token-here"

# Windows PowerShell
$env:WPSCAN_API_TOKEN="your-token-here"

# Windows CMD
set WPSCAN_API_TOKEN=your-token-here

# Permanent (Linux/macOS)
echo 'export WPSCAN_API_TOKEN="your-token"' >> ~/.bashrc
source ~/.bashrc
```

### `WADUH_OUTPUT`

**Default output directory**

```bash
export WADUH_OUTPUT="$HOME/waduh_scans"
python waduh_v3.py -u https://target.com
# Outputs to ~/waduh_scans/
```

### `WADUH_WEBHOOK`

**Default webhook URL**

```bash
export WADUH_WEBHOOK="https://hooks.slack.com/your/webhook"
python waduh_v3.py -u https://target.com
# Sends notifications to webhook
```

---

## Help Command

### View All Options

```bash
python waduh_v3.py --help
python waduh_v3.py -h
```

### Version Information

```bash
python waduh_v3.py --version
```

---

## Common Command Combinations

### Complete Automated Assessment

```bash
python waduh_v3.py \
  -u https://target.com \
  --deep \
  --advanced \
  --wpscan-token $WPSCAN_API_TOKEN \
  --export-metasploit \
  --export-sqlmap \
  --export-nuclei \
  --export-burp \
  --generate-pocs \
  --generate-wordlist \
  --scan-secrets \
  --scan-cors \
  --scan-ssl \
  --cvss-scoring \
  --webhook $WADUH_WEBHOOK \
  -o ./$(date +%Y%m%d)_complete_scan \
  -v
```

### Quick Triage

```bash
python waduh_v3.py \
  -u https://target.com \
  --wpscan-token $WPSCAN_API_TOKEN \
  -o ./quick_triage
```

### Specific Vulnerability Focus

```bash
# SQL injection focus
python waduh_v3.py -u https://target.com \
  --test-sqli \
  --export-sqlmap

# SSRF/XXE focus
python waduh_v3.py -u https://target.com \
  --test-xxe \
  --test-ssrf \
  --generate-pocs

# Information gathering
python waduh_v3.py -u https://target.com \
  --scan-secrets \
  --generate-wordlist \
  --deep
```

---

[⬅️ Back to Home](Home) | [➡️ Next: Quick Start Tutorial](Quick-Start-Tutorial)
