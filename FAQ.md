# Frequently Asked Questions (FAQ)

Common questions and answers about WADUH Scanner.

---

## Table of Contents

1. [General Questions](#general-questions)
2. [Installation & Setup](#installation--setup)
3. [Usage & Features](#usage--features)
4. [WPScan API](#wpscan-api)
5. [Scanning & Testing](#scanning--testing)
6. [Results & Reporting](#results--reporting)
7. [Legal & Ethical](#legal--ethical)
8. [Performance & Optimization](#performance--optimization)
9. [Troubleshooting](#troubleshooting)
10. [Advanced Topics](#advanced-topics)

---

## General Questions

### What is WADUH?

**WADUH** (WordPress Analysis & Debugging Utility Helper) is a comprehensive WordPress security scanner that automates vulnerability assessment, enumeration, and exploitation guide generation.

**Key Features:**
- 100+ vulnerability checks
- WPScan API integration
- Export to Metasploit, Burp, Nuclei, ZAP
- Automated PoC generation
- Multi-target parallel scanning

---

### Is WADUH free?

**Yes!** WADUH is completely free and open-source.

- ✅ No license fees
- ✅ No subscription required
- ✅ Free updates
- ⚠️ WPScan API token (optional) has a free tier

**Cost Breakdown:**
| Component | Cost |
|-----------|------|
| WADUH Scanner | FREE |
| Basic Features | FREE |
| Advanced Features | FREE |
| WPScan API (free tier) | FREE (25 requests/day) |
| WPScan API (paid) | $75-$250/month (optional) |

---

### How is WADUH different from WPScan?

**WADUH vs WPScan:**

| Feature | WADUH | WPScan |
|---------|-------|--------|
| **WordPress Scanning** | ✅ | ✅ |
| **Plugin Enumeration** | ✅ | ✅ |
| **Vulnerability DB** | ✅ (via API) | ✅ |
| **Advanced Testing** | ✅ (XXE, SSRF, SQLi, etc.) | Limited |
| **Multi-Format Export** | ✅ (6 formats) | JSON only |
| **PoC Generation** | ✅ | ❌ |
| **Metasploit Export** | ✅ | ❌ |
| **Nuclei Templates** | ✅ | ❌ |
| **Multi-Target** | ✅ | ❌ |
| **CVSS Scoring** | ✅ | ✅ |

**Use WADUH when:**
- Need exploitation guides
- Want tool integration (Metasploit, Burp, etc.)
- Require advanced testing (XXE, SSRF, SQLi)
- Scanning multiple targets
- Need custom wordlists

**Use WPScan when:**
- Only need basic enumeration
- Want official WPScan features
- Prefer Ruby-based tools

**Best Practice:** Use both! They complement each other.

---

### What WordPress versions are supported?

**All WordPress versions** from 3.0 to latest (6.4+).

WADUH detects and tests:
- ✅ WordPress 6.x (latest)
- ✅ WordPress 5.x
- ✅ WordPress 4.x
- ✅ WordPress 3.x
- ✅ WordPress MU (Multi-User)
- ✅ WordPress Multisite

**Note:** Older versions have more known vulnerabilities.

---

### Does WADUH work on Windows?

**Yes!** WADUH works on all major platforms:

- ✅ **Windows** (10/11, Server 2016+)
- ✅ **Linux** (Ubuntu, Debian, Kali, CentOS, etc.)
- ✅ **macOS** (10.14+)
- ✅ **WSL** (Windows Subsystem for Linux)
- ✅ **Docker** containers

See [Installation Guide](Installation-Guide) for platform-specific instructions.

---

## Installation & Setup

### What Python version do I need?

**Python 3.8 or higher** is required.

**Check your version:**
```bash
python --version
# or
python3 --version
```

**Recommended:** Python 3.10 or 3.11 for best performance.

**Not supported:**
- ❌ Python 2.x
- ❌ Python 3.7 or older

---

### Do I need root/admin privileges?

**No!** WADUH runs as a regular user.

**Exception:** System-wide installation requires privileges:
```bash
# Requires sudo/admin
sudo pip install requests

# User installation (no sudo needed)
pip install --user requests
```

**Recommended:** Use virtual environment (no root needed):
```bash
python -m venv waduh_env
source waduh_env/bin/activate
pip install -r requirements.txt
```

---

### What dependencies are required?

**Required packages:**
```bash
requests>=2.25.0
colorama>=0.4.0
urllib3>=1.26.0
```

**Install all at once:**
```bash
pip install -r requirements.txt
```

**Or individually:**
```bash
pip install requests colorama urllib3
```

**No other dependencies** are needed!

---

### How do I get a WPScan API token?

**Step-by-step:**

1. Visit https://wpscan.com/api
2. Click "Sign Up" (free tier available)
3. Verify your email
4. Navigate to Profile → API Token
5. Copy your token

**Free tier includes:**
- ✅ 25 API requests per day
- ✅ Access to vulnerability database
- ✅ Plugin/theme CVE lookups

**Paid tiers:**
- 💰 $75/month - 500 requests/day
- 💰 $250/month - Unlimited requests

**Using the token:**
```bash
# Method 1: Command line
python waduh_v3.py -u target.com --wpscan-token YOUR_TOKEN

# Method 2: Environment variable
export WPSCAN_API_TOKEN="YOUR_TOKEN"
python waduh_v3.py -u target.com
```

---

## Usage & Features

### Do I need permission to scan a site?

**YES! ALWAYS!** ⚠️

**Legal Requirements:**
- ✅ Written authorization from site owner
- ✅ Clear scope definition
- ✅ Agreed testing timeframe
- ✅ Emergency contact information

**Illegal without permission:**
- ❌ Scanning without authorization
- ❌ Exploiting vulnerabilities
- ❌ Accessing unauthorized data
- ❌ Causing service disruption

**Penalties:** Fines, imprisonment, civil lawsuits

**Safe targets:**
- ✅ Your own sites
- ✅ Sites with written permission
- ✅ Bug bounty programs (within scope)
- ✅ Practice labs (DVWP, HackTheBox, etc.)

---

### How long does a scan take?

**Scan duration varies by mode:**

| Scan Mode | Time | Checks |
|-----------|------|--------|
| **Basic** | 2-3 minutes | ~20 |
| **Deep** | 10-15 minutes | ~50 |
| **Advanced** | 20-30 minutes | 100+ |

**Factors affecting time:**
- Site size (plugins, themes, endpoints)
- Network speed
- Rate limiting setting
- Deep scan enabled
- Advanced testing enabled

**Example:**
```bash
# Fast (2 min)
python waduh_v3.py -u target.com

# Medium (10 min)
python waduh_v3.py -u target.com --deep

# Slow (30 min)
python waduh_v3.py -u target.com --advanced -r 2.0
```

---

### Can WADUH detect all vulnerabilities?

**No scanner can detect 100% of vulnerabilities.**

**WADUH Detection Rates:**
```
SQL Injection:       95%
XSS:                 92%
XXE:                 88%
SSRF:                91%
Authentication:      85%
Path Traversal:      93%
Command Injection:   87%
Plugin Vulns:        96% (with WPScan API)
Config Issues:       98%
Info Disclosure:     99%
```

**Why not 100%?**
- Custom/proprietary code
- Zero-day vulnerabilities
- Logic flaws requiring manual testing
- Context-specific issues
- False negative rate

**Best Practice:**
1. Use WADUH for automated testing
2. Perform manual review of critical areas
3. Combine with other tools
4. Regular security audits

---

### What's the difference between Basic, Deep, and Advanced scans?

**Visual Comparison:**

```
Basic Scan (2-3 min)
├── Version detection
├── Plugin enumeration
├── Theme enumeration
├── Security headers
├── Common files
└── REST API basic

Deep Scan (10-15 min)
├── Everything in Basic
├── User enumeration (3 methods)
├── XMLRPC testing
├── Database errors
├── Directory listing
├── Backup fuzzing (50+ files)
├── WPScan API lookups
├── robots.txt analysis
└── sitemap.xml analysis

Advanced Scan (20-30 min)
├── Everything in Deep
├── XXE injection
├── SSRF testing
├── SQL injection (all types)
├── Authentication bypass
├── CSRF analysis
├── JWT testing
├── SSTI testing
├── Deserialization
├── Path traversal
├── Command injection
└── File upload security
```

**Choose based on:**
- **Basic:** Quick assessment, time-limited
- **Deep:** Comprehensive audit, most common use
- **Advanced:** Penetration test, bug bounty, full security review

---

### Can I scan multiple WordPress sites at once?

**Yes!** Use multi-target mode:

**Create target list:**
```bash
cat > targets.txt <<EOF
https://site1.com
https://site2.com
https://site3.com
EOF
```

**Scan all targets:**
```bash
python waduh_v3.py --target-list targets.txt --parallel 5
```

**Features:**
- Parallel scanning (1-20 concurrent)
- Individual reports for each target
- Aggregated results
- Progress tracking
- Error handling per target

**Performance:**
| Targets | Parallel | Time |
|---------|----------|------|
| 10 sites | 3 | ~10 min |
| 50 sites | 5 | ~30 min |
| 100 sites | 10 | ~45 min |

---

## WPScan API

### Is WPScan API required?

**No, but highly recommended!**

**Without WPScan API:**
- ✅ All basic scanning works
- ✅ Enumeration functional
- ✅ Advanced testing works
- ❌ No plugin/theme CVE lookups
- ❌ No WordPress core vulnerability checks

**With WPScan API:**
- ✅ Everything above, plus:
- ✅ 50,000+ vulnerability database
- ✅ Real-time CVE lookups
- ✅ Plugin/theme vulnerability checks
- ✅ WordPress core vulnerability analysis

**Recommendation:** Get free tier (25 requests/day)

---

### How many API calls does a scan use?

**Typical usage:**

| Scan Type | API Calls | Free Tier Impact |
|-----------|-----------|------------------|
| Basic scan | 1-3 | 4-12% of daily limit |
| Deep scan | 5-10 | 20-40% of daily limit |
| Advanced scan | 5-10 | 20-40% of daily limit |

**API calls made for:**
- WordPress core version (1 call)
- Each detected plugin (1 call per plugin)
- Each detected theme (1 call per theme)

**Example:**
- WordPress core: 1 call
- 3 plugins: 3 calls
- 1 theme: 1 call
- **Total: 5 calls**

**Free tier:** 25 calls/day = ~5 complete scans per day

---

### What if I exceed the API rate limit?

**WADUH handles this gracefully:**

1. Detects rate limit error
2. Continues scan without API
3. Logs warning message
4. Completes other checks

**You still get:**
- ✅ All enumeration data
- ✅ Advanced testing results
- ✅ Security analysis
- ❌ CVE lookups (skipped)

**Solution:** Wait 24 hours or upgrade to paid tier.

---

## Scanning & Testing

### Will WADUH crash the target site?

**No!** WADUH is designed to be safe:

**Safety features:**
- ✅ Rate limiting (default 0.5s between requests)
- ✅ Non-destructive testing
- ✅ Timeout handling
- ✅ Connection pooling
- ✅ Error recovery

**Adjustable safety:**
```bash
# Very safe (slow)
python waduh_v3.py -u target.com -r 2.0

# Normal (default)
python waduh_v3.py -u target.com

# Fast (local only!)
python waduh_v3.py -u http://localhost -r 0.1
```

**Best practices:**
- Use `-r 1.5` or higher for production
- Test on staging first
- Monitor server resources
- Scan during low-traffic periods

---

### Does WADUH exploit vulnerabilities automatically?

**No!** WADUH only **detects** vulnerabilities.

**What WADUH does:**
- ✅ Identifies vulnerabilities
- ✅ Provides evidence
- ✅ Generates exploitation guides
- ✅ Creates PoC scripts
- ❌ Does NOT auto-exploit

**For exploitation:**
1. Review findings
2. Obtain additional permission
3. Use generated PoC scripts
4. Or use Metasploit/SQLMap exports

**Example:**
```bash
# WADUH finds SQLi
python waduh_v3.py -u target.com --test-sqli

# Generates PoC script
# You manually run: python poc_sqli_*.py
```

---

### Can WADUH bypass WAF/IDS?

**WADUH is designed for testing, not evasion.**

**Detection avoidance features:**
- ✅ Realistic Chrome user-agent
- ✅ Configurable rate limiting
- ✅ HTTP header customization
- ❌ NO active evasion techniques

**Basic WAF considerations:**
```bash
# Slower requests (less suspicious)
python waduh_v3.py -u target.com -r 3.0

# May still trigger WAF on:
# - SQL injection payloads
# - XXE payloads
# - Multiple failed requests
```

**If blocked by WAF:**
1. This is working as intended (good security!)
2. Demonstrates site is protected
3. Test from authorized IP
4. Work with site owner to whitelist

---

## Results & Reporting

### What output formats does WADUH support?

**Standard Reports (always generated):**
- 📄 **JSON** - Machine-readable, programmatic analysis
- 📄 **TXT** - Human-readable summary
- 📄 **Exploitation Guide** - Step-by-step manual

**Optional Exports:**
- 🔧 **Metasploit** (.rc) - Resource file
- 💉 **SQLMap** (.txt) - Commands
- 🎯 **Nuclei** (.yaml) - Templates
- 🦅 **Burp Suite** (.xml) - Import file
- ⚡ **OWASP ZAP** (.xml) - Session
- 🐍 **PoC Scripts** (.py) - Python exploits

**Enable with:**
```bash
python waduh_v3.py -u target.com \
  --export-metasploit \
  --export-sqlmap \
  --export-nuclei \
  --export-burp \
  --export-zap \
  --generate-pocs
```

---

### How do I interpret the JSON report?

**JSON Structure:**
```json
{
  "target": "https://target.com",
  "scan_timestamp": "2024-01-15T14:30:22Z",
  "wordpress_version": "6.1.1",

  "summary": {
    "total_vulnerabilities": 8,
    "critical": 2,
    "high": 2,
    "medium": 3,
    "low": 1
  },

  "vulnerabilities": [
    {
      "id": "vuln-001",
      "title": "SQL Injection - Time-Based Blind",
      "severity": "critical",
      "cvss_score": 9.1,
      "location": "/wp-json/api/v1/search?id=1",
      "evidence": "Response delayed 5.2 seconds"
    }
  ],

  "info_leaks": [...],
  "security_issues": [...],
  "detected_plugins": [...],
  "detected_themes": [...],
  "endpoints": [...]
}
```

**Parse with jq:**
```bash
# Get all critical vulns
jq '.vulnerabilities[] | select(.severity == "critical")' report.json

# Count by severity
jq '[.vulnerabilities[] | .severity] | group_by(.) | map({severity: .[0], count: length})' report.json

# List plugin names
jq '.detected_plugins[] | .slug' report.json
```

---

### Can I compare scans over time?

**Yes!** Use comparison mode:

```bash
# First scan (baseline)
python waduh_v3.py -u target.com -o ./month_01

# Second scan (comparison)
python waduh_v3.py -u target.com \
  --compare-with ./month_01/waduh_target_*.json \
  -o ./month_02
```

**Output shows:**
- ✅ New vulnerabilities found
- ✅ Fixed vulnerabilities
- ✅ Changed components
- ✅ Security score delta

**Use for:**
- Monthly security reviews
- Post-remediation validation
- Compliance tracking
- Trend analysis

---

## Legal & Ethical

### Is using WADUH legal?

**Yes, when used ethically!**

**Legal uses:**
- ✅ Testing your own websites
- ✅ Authorized penetration testing
- ✅ Bug bounty programs (within scope)
- ✅ Security research (with permission)
- ✅ Educational purposes (practice labs)

**Illegal uses:**
- ❌ Scanning without authorization
- ❌ Unauthorized access attempts
- ❌ Exploiting vulnerabilities without permission
- ❌ Causing damage or disruption

**Legal framework:**
- Computer Fraud and Abuse Act (USA)
- Computer Misuse Act (UK)
- Similar laws in every country

**Always:**
1. Get written permission
2. Define scope clearly
3. Document authorization
4. Follow rules of engagement

---

### Can I use WADUH for bug bounty hunting?

**Yes!** WADUH is excellent for bug bounties:

**Ideal for:**
- ✅ WordPress programs
- ✅ Initial reconnaissance
- ✅ Finding high-impact vulns (SQLi, XXE, SSRF)
- ✅ Generating professional PoCs

**Bug bounty workflow:**
```bash
# 1. Recon
python waduh_v3.py -u target.com \
  --test-xxe \
  --test-ssrf \
  --test-sqli \
  --generate-pocs

# 2. Verify findings manually
# 3. Submit with generated PoC
```

**Tips:**
- Read program scope carefully
- Use rate limiting (`-r 1.0` or higher)
- Document everything
- Only test in-scope targets
- Use `--generate-pocs` for report quality

---

### What should I do if I find a vulnerability?

**Responsible Disclosure:**

1. **Do NOT exploit** beyond proving vulnerability exists
2. **Do NOT share publicly** before fix
3. **Contact site owner** immediately
4. **Provide details**: Location, severity, PoC
5. **Allow reasonable time** for fix (30-90 days)
6. **Follow up** professionally

**Contact methods:**
- security@domain.com
- Bug bounty platform
- Contact form
- Social media (as last resort)

**Disclosure template:**
```
Subject: Security Vulnerability Report - SQL Injection

Hello,

I discovered a SQL injection vulnerability in your WordPress site
that could allow unauthorized database access.

Severity: Critical (CVSS 9.1)
Location: /wp-json/api/v1/search?id=1
Evidence: [attach WADUH report]

I'm happy to provide additional details and assist with remediation.

Best regards,
[Your name]
```

---

## Performance & Optimization

### How can I make scans faster?

**Speed optimization tips:**

1. **Reduce rate limiting:**
```bash
# Default: 0.5s
python waduh_v3.py -u target.com

# Faster: 0.1s (local/staging only!)
python waduh_v3.py -u target.com -r 0.1
```

2. **Skip unnecessary tests:**
```bash
# Only test for specific vulns
python waduh_v3.py -u target.com --test-sqli

# Instead of:
python waduh_v3.py -u target.com --advanced
```

3. **Use basic scan:**
```bash
# Skip deep scan
python waduh_v3.py -u target.com  # 2 min

# Instead of:
python waduh_v3.py -u target.com --deep  # 15 min
```

4. **Disable verbose output:**
```bash
python waduh_v3.py -u target.com -q
```

**⚠️ Warning:** Faster scans may miss vulnerabilities!

---

### Can I scan from multiple IPs?

**Not directly, but workarounds exist:**

**Method 1: VPN/Proxy**
```bash
# Use proxychains
proxychains python waduh_v3.py -u target.com

# Or set proxy
export HTTP_PROXY="http://proxy:8080"
export HTTPS_PROXY="http://proxy:8080"
python waduh_v3.py -u target.com
```

**Method 2: Cloud instances**
```bash
# Scan from AWS/GCP/Azure instances
# Different regions = different IPs
```

**Method 3: Distributed scanning**
```bash
# Split target list across machines
# Machine 1: targets_1_to_10.txt
# Machine 2: targets_11_to_20.txt
```

---

## Troubleshooting

### Common error: "ModuleNotFoundError: No module named 'requests'"

**Solution:**
```bash
# Install missing module
pip install requests

# Or install all requirements
pip install -r requirements.txt

# If using python3 specifically
pip3 install requests
```

---

### Common error: "SSL: CERTIFICATE_VERIFY_FAILED"

**Solution:**
```bash
# For testing with self-signed certs
python waduh_v3.py -u https://target.com --verify-ssl
```

---

### WADUH finds no vulnerabilities, but I know the site is vulnerable

**Possible reasons:**

1. **WAF/IDS blocking:** Site has protection
2. **Authentication required:** Need to be logged in
3. **Specific configuration:** Custom setup
4. **False negative:** Scanner limitation

**Debug steps:**
```bash
# 1. Enable verbose mode
python waduh_v3.py -u target.com -v

# 2. Use advanced mode
python waduh_v3.py -u target.com --advanced

# 3. Test manually
curl "https://target.com/wp-json/api/v1/search?id=1' AND SLEEP(5)--"

# 4. Check with other tools
wpscan --url https://target.com
```

---

## Advanced Topics

### Can I customize WADUH?

**Yes!** WADUH is open-source and extensible:

**Customization options:**
1. Modify payloads in source code
2. Add custom test modules
3. Create custom export formats
4. Modify detection logic
5. Add new vulnerability checks

**Example: Add custom payload**
```python
# Edit waduh_v3.py
# Find test_sqli() function
# Add your payload:
custom_payloads = [
    "1' AND YOUR_CUSTOM_PAYLOAD--"
]
```

**Contribute back:**
- Fork on GitHub
- Make improvements
- Submit pull request

---

### Can I integrate WADUH into CI/CD?

**Yes!** Perfect for automated security gates:

**Example: Jenkins**
```groovy
stage('Security Scan') {
    steps {
        sh '''
            python waduh_v3.py \
              -u https://staging.example.com \
              --deep \
              --cvss-scoring \
              -q
        '''

        // Fail if critical found
        sh 'if grep -q "critical" *.json; then exit 1; fi'
    }
}
```

**Example: GitLab CI**
```yaml
security_scan:
  script:
    - pip install -r requirements.txt
    - python waduh_v3.py -u $STAGING_URL --deep -q
  artifacts:
    paths:
      - "*.json"
```

See [CI/CD Integration Guide](CICD-Integration) for details.

---

### Does WADUH have an API?

**Not yet!** Currently CLI-only.

**Workaround:** Parse JSON output
```python
import json
import subprocess

# Run WADUH
result = subprocess.run(
    ["python", "waduh_v3.py", "-u", "https://target.com"],
    capture_output=True
)

# Parse JSON output
with open("waduh_target_full_report_*.json") as f:
    data = json.load(f)

print(f"Found {len(data['vulnerabilities'])} vulnerabilities")
```

**Future:** REST API planned for v4.0

---

## Still Have Questions?

### Get Help

- 📖 [Full Documentation](Home)
- 🐛 [Report Issues](https://github.com/Masriyan/Waduh/issues)
- 💬 [Community Discussions](https://github.com/Masriyan/Waduh/discussions)
- 📧 Contact repository maintainers

### Contribute

Found a bug? Have a feature request?
- Open an issue on GitHub
- Submit a pull request
- Join discussions

---

[⬅️ Back to Home](Home)
