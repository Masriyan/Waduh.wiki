# Quick Start Tutorial

Get up and running with WADUH Scanner in 5 minutes!

---

## Welcome to WADUH!

This tutorial will guide you through your first WordPress security scan. By the end, you'll understand how to:

- ✅ Run a basic scan
- ✅ Interpret results
- ✅ Generate reports
- ✅ Use advanced features

**Time Required:** 5-10 minutes

---

## Step 1: Installation (2 minutes)

### Option A: Quick Install

```bash
# Clone repository
git clone https://github.com/Masriyan/Waduh.git
cd Waduh

# Install dependencies
pip install -r requirements.txt

# Verify installation
python waduh_v3.py --help
```

### Option B: Manual Install

```bash
# Install Python 3.8+
# Install pip

# Install required packages
pip install requests colorama urllib3

# Download WADUH
git clone https://github.com/Masriyan/Waduh.git
cd Waduh

# Test
python waduh_v3.py --help
```

✅ **Checkpoint:** You should see the help menu with all options listed.

---

## Step 2: Your First Scan (3 minutes)

### 2.1 Interactive Mode

The easiest way to get started:

```bash
python waduh_v3.py
```

**What happens:**
```
    ========================================
      W.A.D.U.H. SCANNER v3.0 - Complete Automation Edition
(Wordpress Analysis & Debugging Utility Helper)
    ========================================
    [!] AUTHORIZED USE ONLY
    [!] DO NOT SCAN TARGETS WITHOUT PERMISSION
    ========================================

[?] Enter Target URL (e.g., http://localhost or https://example.com):
```

**Try it:** Enter `https://wordpress.org` (public WordPress site)

```
[?] Enter Target URL: https://wordpress.org
[*] Target set to: https://wordpress.org

[*] Attempting to connect to: https://wordpress.org ...
[+] Connection Established! (HTTP 200)
    Server header: nginx
```

### 2.2 Direct URL Mode

Skip the prompt:

```bash
python waduh_v3.py -u https://wordpress.org
```

**Output you'll see:**

```
[*] Attempting to detect WordPress version...
[+] WordPress Version Detected: 6.4.2
[*] Checking security-related HTTP headers...
    [-] Content-Security-Policy: (missing)
    [-] X-Frame-Options: (missing)
[*] Checking common WordPress artifacts...
    Login page (/wp-login.php) -> HTTP 200 [Login page exposed]
[*] Starting REST API Analysis (/wp-json)...
[+] REST API is Exposed (Status 200 OK)
    Site Name: WordPress.org
[*] Listing ALL Available Endpoints (67 found):
```

✅ **Checkpoint:** Scan completes successfully with findings listed.

---

## Step 3: Understanding Results (2 minutes)

### What WADUH Found

WADUH groups findings into categories:

```
┌─────────────────────────────────────────┐
│          Finding Categories             │
├─────────────────────────────────────────┤
│  🔴 CRITICAL  - Immediate action needed │
│  🟠 HIGH      - Fix within 7 days       │
│  🟡 MEDIUM    - Fix within 30 days      │
│  🟢 LOW       - Fix when possible       │
│  ℹ️  INFO     - Informational           │
└─────────────────────────────────────────┘
```

### Example Output Breakdown

```
[!] VULNERABILITIES FOUND: 3

  CRITICAL (1):
    - SQL Injection: /wp-json/api/v1/search?id=1

  HIGH (1):
    - XMLRPC Enabled with dangerous methods

  MEDIUM (1):
    - User enumeration via REST API

[!] INFORMATION LEAKS: 2
    - WordPress Version Exposed (6.1.1)
    - Server Header Exposed (nginx/1.18)

[!] SECURITY MISCONFIGURATIONS: 5
    - Missing Security Headers
    - Directory Listing Enabled
    - ...
```

### What Each Section Means

| Section | What It Tells You |
|---------|------------------|
| **Vulnerabilities** | Exploitable security flaws |
| **Information Leaks** | Data you're exposing |
| **Security Issues** | Configuration problems |
| **Detected Plugins** | Installed WordPress plugins |
| **REST API Endpoints** | Exposed API routes |

---

## Step 4: Viewing Reports (1 minute)

### Default Reports

WADUH automatically creates 3 reports:

```bash
# After scan completes
ls -lh

# You'll see:
# waduh_wordpress.org_full_report_20240115_143022.json
# waduh_wordpress.org_endpoints_20240115_143022.json
# waduh_wordpress.org_endpoints_20240115_143022.txt
# waduh_wordpress.org_exploitation_guide_20240115_143022.txt
```

### View JSON Report

```bash
cat waduh_wordpress.org_full_report_*.json | jq '.'
```

**Sample:**
```json
{
  "target": "https://wordpress.org",
  "scan_timestamp": "2024-01-15T14:30:22Z",
  "wordpress_version": "6.4.2",
  "summary": {
    "total_vulnerabilities": 3,
    "critical": 1,
    "high": 1,
    "medium": 1
  },
  "vulnerabilities": [
    {
      "title": "SQL Injection",
      "severity": "critical",
      "cvss_score": 9.1,
      "location": "/wp-json/api/v1/search?id=1"
    }
  ]
}
```

### View Text Report

```bash
cat waduh_wordpress.org_endpoints_*.txt
```

**Human-readable format:**
```
W.A.D.U.H. REST API Report for https://wordpress.org
Generated (UTC): 20240115_143022

=== SUMMARY ===
Total routes: 67
Category counts: {'Core': 45, 'Plugin': 15, 'Custom': 7}
Method counts: {'GET': 52, 'POST': 23, 'DELETE': 5}
Write-capable endpoints: 23
Potential user-enum endpoints: 3
```

---

## Step 5: Save Results to Directory (1 minute)

### Organize Your Scans

```bash
# Create output directory
mkdir -p ~/waduh_scans

# Run scan with output directory
python waduh_v3.py -u https://target.com -o ~/waduh_scans/target_scan
```

**Result:**
```
~/waduh_scans/target_scan/
├── waduh_target_full_report_20240115_143022.json
├── waduh_target_endpoints_20240115_143022.json
├── waduh_target_endpoints_20240115_143022.txt
└── waduh_target_exploitation_guide_20240115_143022.txt
```

---

## Step 6: Advanced Features (Optional)

### 6.1 Deep Scan Mode

More thorough testing:

```bash
python waduh_v3.py -u https://target.com --deep
```

**Additional checks:**
- ✅ Enhanced user enumeration (3 methods)
- ✅ XMLRPC vulnerability testing
- ✅ Database error detection
- ✅ Backup file fuzzing (50+ patterns)
- ✅ Plugin version detection
- ✅ Theme version detection

**Time:** 10-15 minutes

### 6.2 WPScan API Integration

Get vulnerability database access:

**Step 1:** Get free API token from https://wpscan.com/api

**Step 2:** Use it:

```bash
python waduh_v3.py -u https://target.com \
  --wpscan-token YOUR_TOKEN_HERE
```

**What you get:**
- ✅ 50,000+ known vulnerabilities
- ✅ Plugin/theme CVE lookups
- ✅ WordPress core vulnerability checks
- ✅ Real-time updates

### 6.3 Export to Other Tools

Generate files for Metasploit, Burp Suite, etc.:

```bash
python waduh_v3.py -u https://target.com \
  --export-metasploit \
  --export-burp \
  --generate-pocs
```

**Output:**
- `waduh_target_metasploit_*.rc` - Metasploit resource file
- `waduh_target_burp_*.xml` - Burp Suite import
- `poc_sqli_*.py` - Ready-to-run Python scripts

### 6.4 Verbose Output

See detailed scanning process:

```bash
python waduh_v3.py -u https://target.com -v
```

**Shows:**
- Every HTTP request made
- Detection logic
- Test payloads used
- Timing information
- Debug messages

---

## Common Use Cases

### Use Case 1: Quick Security Check

```bash
python waduh_v3.py -u https://mysite.com
```

**When:** Initial assessment, quick triage
**Time:** 2-3 minutes

### Use Case 2: Comprehensive Audit

```bash
python waduh_v3.py -u https://mysite.com \
  --deep \
  --wpscan-token YOUR_TOKEN \
  -o ./audit_results
```

**When:** Security audit, compliance check
**Time:** 10-15 minutes

### Use Case 3: Bug Bounty Hunting

```bash
python waduh_v3.py -u https://target.com \
  --test-xxe \
  --test-ssrf \
  --test-sqli \
  --generate-pocs
```

**When:** Looking for high-impact vulnerabilities
**Time:** 15-20 minutes

### Use Case 4: Penetration Testing

```bash
python waduh_v3.py -u https://target.com \
  --advanced \
  --export-metasploit \
  --export-sqlmap \
  --cvss-scoring \
  -v
```

**When:** Full pentest engagement
**Time:** 20-30 minutes

---

## Troubleshooting

### Problem: "Connection Failed"

```
[!] Connection Failed.
```

**Solutions:**

1. Check URL format:
```bash
# ✅ Correct
python waduh_v3.py -u https://target.com

# ❌ Wrong
python waduh_v3.py -u target.com  # Missing http://
```

2. Check internet connection:
```bash
ping target.com
```

3. Test manually:
```bash
curl https://target.com
```

### Problem: "SSL Certificate Error"

```
[!] SSL Certificate Error.
```

**Solution:**
```bash
# For testing environments with self-signed certs
python waduh_v3.py -u https://target.com --verify-ssl
```

### Problem: "No WordPress Detected"

```
[-] WordPress Version is hidden
```

**This is normal!** Many sites hide version info. WADUH will still scan.

**To verify it's WordPress:**
```bash
curl https://target.com/wp-login.php
# If you see a login page, it's WordPress
```

### Problem: Command Not Found

```bash
python: command not found
```

**Try:**
```bash
python3 waduh_v3.py -u https://target.com
```

**Or install Python:**
```bash
# Ubuntu/Debian
sudo apt install python3

# macOS
brew install python3

# Windows
# Download from python.org
```

---

## Next Steps

### Learn More

Now that you've completed your first scan:

1. 📖 **Read [Command Reference](Command-Reference)** - Learn all options
2. 🎯 **Try [Scenario Walkthroughs](Scenario-Walkthroughs)** - Real-world examples
3. 🔍 **Explore [Vulnerability Matrix](Vulnerability-Matrix)** - All 100+ tests
4. 🛠️ **Check [Export Formats](Export-Formats)** - Integration with tools
5. 📊 **Review [Understanding Reports](Understanding-Reports)** - Deep dive into results

### Practice Targets

Safe, legal targets for practice:

| Target | URL | Purpose |
|--------|-----|---------|
| **WordPress.org** | https://wordpress.org | Public WordPress site |
| **Your Local Site** | http://localhost | Dev environment |
| **DVWP** | Docker: wpscanteam/vulnerablewordpress | Deliberately vulnerable |

### Join the Community

- 🐛 [Report Issues](https://github.com/Masriyan/Waduh/issues)
- 💬 [Discussions](https://github.com/Masriyan/Waduh/discussions)
- ⭐ [Star on GitHub](https://github.com/Masriyan/Waduh)

---

## Quick Reference Card

```
┌──────────────────────────────────────────────────────┐
│            WADUH Quick Reference                     │
├──────────────────────────────────────────────────────┤
│                                                      │
│  Basic Scan:                                         │
│  $ python waduh_v3.py -u https://target.com         │
│                                                      │
│  Deep Scan:                                          │
│  $ python waduh_v3.py -u URL --deep                 │
│                                                      │
│  With WPScan:                                        │
│  $ python waduh_v3.py -u URL --wpscan-token TOKEN   │
│                                                      │
│  Save Results:                                       │
│  $ python waduh_v3.py -u URL -o ./results           │
│                                                      │
│  Verbose Mode:                                       │
│  $ python waduh_v3.py -u URL -v                     │
│                                                      │
│  Export Tools:                                       │
│  $ python waduh_v3.py -u URL --export-metasploit    │
│                                                      │
│  Advanced Mode:                                      │
│  $ python waduh_v3.py -u URL --advanced             │
│                                                      │
│  Help:                                               │
│  $ python waduh_v3.py --help                        │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## Congratulations! 🎉

You've completed the WADUH Quick Start Tutorial!

You now know how to:
- ✅ Install WADUH
- ✅ Run your first scan
- ✅ Interpret results
- ✅ Generate reports
- ✅ Use advanced features

**Happy Scanning!** (Authorized targets only! 😊)

---

[⬅️ Back to Home](Home) | [➡️ Next: Command Reference](Command-Reference)
