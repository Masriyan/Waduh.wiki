# Scan Flow Diagrams

Complete visual representation of WADUH's scanning process with detailed flowcharts and decision trees.

---

## Table of Contents

1. [Master Scan Flow](#master-scan-flow)
2. [Phase-by-Phase Breakdown](#phase-by-phase-breakdown)
3. [Decision Trees](#decision-trees)
4. [Module Interaction Diagrams](#module-interaction-diagrams)
5. [Export Pipeline](#export-pipeline)

---

## Master Scan Flow

### Complete Scan Process Overview

```mermaid
graph TD
    A[Start WADUH] --> B{Target Specified?}
    B -->|No| C[Interactive Mode:<br/>Prompt for URL]
    B -->|Yes| D[Validate Target URL]
    C --> D
    D --> E{Connection Test}
    E -->|Failed| F[Error: Connection Failed<br/>Check SSL/Network]
    E -->|Success| G[Initialize Scanner]

    G --> H[Phase 1: Reconnaissance]
    H --> I[Phase 2: Enumeration]
    I --> J{Deep Scan Enabled?}
    J -->|No| K[Phase 3: Basic Vulnerability Assessment]
    J -->|Yes| L[Phase 3: Deep Vulnerability Assessment]

    K --> M{Advanced Mode?}
    L --> M
    M -->|No| N[Phase 4: Report Generation]
    M -->|Yes| O[Phase 4: Advanced Testing]
    O --> N

    N --> P{Export Options Set?}
    P -->|Yes| Q[Generate Export Files:<br/>Metasploit/Burp/Nuclei/etc.]
    P -->|No| R[Generate Standard Reports]
    Q --> S[Final Report Summary]
    R --> S

    S --> T{Webhook Configured?}
    T -->|Yes| U[Send Notifications]
    T -->|No| V[Display Results]
    U --> V
    V --> W[End Scan]

    F --> X[Exit with Error]

    style A fill:#90EE90
    style W fill:#90EE90
    style F fill:#FFB6C1
    style X fill:#FFB6C1
    style O fill:#FFD700
    style Q fill:#87CEEB
```

---

## Phase-by-Phase Breakdown

### Phase 1: Reconnaissance

```mermaid
graph LR
    A[Phase 1 Start] --> B[Check Connection]
    B --> C[Fingerprint Server]
    C --> D[Detect WordPress]
    D --> E{WordPress Found?}
    E -->|Yes| F[Proceed to Phase 2]
    E -->|No| G[Warning: May not be WordPress]
    G --> F

    B --> H[Collect Headers]
    H --> I[Analyze Server Info]
    I --> J[Check SSL/TLS]

    style A fill:#90EE90
    style F fill:#90EE90
    style G fill:#FFD700
```

**Details:**
1. **Connection Test** - TCP handshake, HTTP response validation
2. **Server Fingerprinting** - Identify web server, version, technologies
3. **WordPress Detection** - Multiple methods (meta tags, paths, REST API)
4. **SSL/TLS Analysis** - Certificate validation, cipher suites, protocol versions

**Output:** Initial connection report, server headers, SSL/TLS info

---

### Phase 2: Enumeration

```mermaid
graph TD
    A[Phase 2: Enumeration] --> B[WordPress Version Detection]
    B --> B1[Method 1: Meta Generator]
    B --> B2[Method 2: readme.html]
    B --> B3[Method 3: RSS Feed]

    A --> C[Plugin Enumeration]
    C --> C1[Parse HTML for wp-content/plugins]
    C --> C2{Deep Scan?}
    C2 -->|Yes| C3[Check readme.txt for versions]
    C2 -->|No| C4[Store plugin names only]

    A --> D[Theme Detection]
    D --> D1[Parse HTML for wp-content/themes]
    D --> D2{Deep Scan?}
    D2 -->|Yes| D3[Check style.css for versions]
    D2 -->|No| D4[Store theme names only]

    A --> E[User Enumeration]
    E --> E1[Author Archive Method]
    E --> E2[REST API /wp/v2/users]
    E --> E3{Deep Scan?}
    E3 -->|Yes| E4[Login Form Differential]

    A --> F[REST API Discovery]
    F --> F1[Query /wp-json/]
    F1 --> F2[Map All Endpoints]
    F2 --> F3[Classify by Namespace]
    F3 --> F4[Identify Write-Capable]
    F4 --> F5[Flag User-Enum Endpoints]

    B1 --> G[Enumeration Complete]
    B2 --> G
    B3 --> G
    C3 --> G
    C4 --> G
    D3 --> G
    D4 --> G
    E4 --> G
    E2 --> G
    E1 --> G
    F5 --> G

    G --> H{WPScan Token?}
    H -->|Yes| I[Query WPScan API]
    I --> I1[Check WP Core Vulns]
    I --> I2[Check Plugin Vulns]
    I --> I3[Check Theme Vulns]
    H -->|No| J[Skip CVE Lookups]

    I3 --> K[Phase 2 Complete]
    J --> K

    style A fill:#87CEEB
    style K fill:#90EE90
```

**Enumeration Techniques:**

| Target | Method | Speed | Accuracy |
|--------|--------|-------|----------|
| WordPress Version | Meta tag parsing | Fast | 95% |
| WordPress Version | readme.html | Fast | 90% |
| WordPress Version | RSS feed | Medium | 85% |
| Plugins | HTML source analysis | Fast | 80% |
| Plugins | Directory fuzzing | Slow | 95% |
| Themes | HTML source analysis | Fast | 85% |
| Users | Author archives | Fast | 90% |
| Users | REST API | Fast | 100% |
| Users | Login differential | Medium | 70% |

---

### Phase 3: Vulnerability Assessment

```mermaid
graph TD
    A[Phase 3: Assessment] --> B{Scan Mode?}

    B -->|Basic| C[Basic Checks]
    C --> C1[Security Headers]
    C --> C2[Common WP Artifacts]
    C --> C3[Directory Listing]
    C --> C4[Sensitive Files]

    B -->|Deep| D[Deep Checks]
    D --> C1
    D --> C2
    D --> C3
    D --> C4
    D --> D1[XMLRPC Testing]
    D --> D2[Database Errors]
    D --> D3[Backup Fuzzing]
    D --> D4[robots.txt Analysis]

    B -->|Advanced| E[Advanced Checks]
    E --> D1
    E --> D2
    E --> D3
    E --> D4
    E --> E1{Test XXE?}
    E --> E2{Test SSRF?}
    E --> E3{Test SQLi?}
    E --> E4{Test Auth Bypass?}
    E --> E5{Test CSRF?}
    E --> E6{Test JWT?}
    E --> E7{Test SSTI?}
    E --> E8{Test Deserial?}
    E --> E9{Test Traversal?}
    E --> E10{Test Command Injection?}

    E1 -->|Yes| F1[XXE Module]
    E2 -->|Yes| F2[SSRF Module]
    E3 -->|Yes| F3[SQLi Module]
    E4 -->|Yes| F4[Auth Bypass Module]
    E5 -->|Yes| F5[CSRF Module]
    E6 -->|Yes| F6[JWT Module]
    E7 -->|Yes| F7[SSTI Module]
    E8 -->|Yes| F8[Deserial Module]
    E9 -->|Yes| F9[Traversal Module]
    E10 -->|Yes| F10[Command Injection Module]

    F1 --> G[Vulnerability Database]
    F2 --> G
    F3 --> G
    F4 --> G
    F5 --> G
    F6 --> G
    F7 --> G
    F8 --> G
    F9 --> G
    F10 --> G

    C4 --> G
    D4 --> G

    G --> H{CVSS Scoring Enabled?}
    H -->|Yes| I[Calculate CVSS Scores]
    H -->|No| J[Use Default Severity]

    I --> K[Phase 3 Complete]
    J --> K

    style A fill:#87CEEB
    style K fill:#90EE90
    style E fill:#FFD700
```

---

### Phase 4: Advanced Testing Modules

#### SQL Injection Testing Flow

```mermaid
graph TD
    A[SQLi Module Start] --> B[Identify Input Points]
    B --> C[REST API Endpoints]
    B --> D[URL Parameters]
    B --> E[POST Form Fields]

    C --> F[Test Point Queue]
    D --> F
    E --> F

    F --> G{For Each Test Point}
    G --> H[Time-Based Testing]
    H --> H1[Inject SLEEP Payload]
    H1 --> H2{Response Delayed?}
    H2 -->|Yes| H3[✓ Time-Based SQLi Found]
    H2 -->|No| I[Error-Based Testing]

    I --> I1[Inject Error Payload]
    I1 --> I2{SQL Error in Response?}
    I2 -->|Yes| I3[✓ Error-Based SQLi Found]
    I2 -->|No| J[Union-Based Testing]

    J --> J1[Inject UNION Payload]
    J1 --> J2{Union Data in Response?}
    J2 -->|Yes| J3[✓ Union-Based SQLi Found]
    J2 -->|No| K[Next Test Point]

    H3 --> L[Record Vulnerability]
    I3 --> L
    J3 --> L

    L --> M{Export SQLMap?}
    M -->|Yes| N[Generate SQLMap Command]
    M -->|No| O[Store Finding]

    N --> P{Generate PoC?}
    O --> P
    P -->|Yes| Q[Create Python PoC Script]
    P -->|No| R[SQLi Module Complete]

    Q --> R
    K --> G

    style H3 fill:#FFB6C1
    style I3 fill:#FFB6C1
    style J3 fill:#FFB6C1
    style R fill:#90EE90
```

#### XXE Testing Flow

```mermaid
graph LR
    A[XXE Module] --> B[Find XML Endpoints]
    B --> C{Endpoint Found?}
    C -->|Yes| D[Send XXE Payload]
    C -->|No| E[No XXE Testing]
    D --> F{Response Contains External Data?}
    F -->|Yes| G[✓ XXE Vulnerability]
    F -->|No| H[Try Alternative Payload]
    H --> I{Response Contains Data?}
    I -->|Yes| G
    I -->|No| J[No XXE Found]
    G --> K[Generate PoC]
    J --> L[End XXE Module]
    K --> L

    style G fill:#FFB6C1
    style L fill:#90EE90
```

#### SSRF Testing Flow

```mermaid
graph TD
    A[SSRF Module] --> B[Identify URL Parameters]
    B --> C[Find Callback-Capable Endpoints]
    C --> D{Test Point Found?}
    D -->|Yes| E[Inject Internal URL]
    D -->|No| F[No SSRF Testing]
    E --> E1[Test: http://localhost]
    E --> E2[Test: http://127.0.0.1]
    E --> E3[Test: http://169.254.169.254]
    E --> E4[Test: file:///etc/passwd]

    E1 --> G{Response Different?}
    E2 --> G
    E3 --> G
    E4 --> G

    G -->|Yes| H[✓ SSRF Vulnerability]
    G -->|No| I[No SSRF Found]

    H --> J[Classify SSRF Type]
    J --> J1[Internal Network Access?]
    J --> J2[Cloud Metadata Access?]
    J --> J3[File System Access?]

    J1 --> K[Generate PoC]
    J2 --> K
    J3 --> K

    K --> L[End SSRF Module]
    I --> L
    F --> L

    style H fill:#FFB6C1
    style L fill:#90EE90
```

---

## Decision Trees

### Scan Type Decision Tree

```mermaid
graph TD
    A{What's Your Goal?} --> B[Quick Security Check]
    A --> C[Comprehensive Audit]
    A --> D[Bug Bounty Hunting]
    A --> E[Red Team Engagement]
    A --> F[CI/CD Security Gate]

    B --> B1[Use: Basic Scan]
    B1 --> B2[Command: -u URL]
    B2 --> B3[Time: 2-3 min]

    C --> C1[Use: Deep + Advanced]
    C1 --> C2[Command: --deep --advanced]
    C2 --> C3[Time: 20-30 min]

    D --> D1[Use: Targeted Advanced]
    D1 --> D2[Command: --test-xxe --test-ssrf<br/>--test-sqli --scan-secrets]
    D2 --> D3[Time: 10-15 min]

    E --> E1[Use: Advanced + Stealth]
    E1 --> E2[Command: --advanced -r 3.0<br/>--scan-subdomains]
    E2 --> E3[Time: 30-60 min]

    F --> F1[Use: Deep + CVSS]
    F1 --> F2[Command: --deep --cvss-scoring<br/>--webhook URL]
    F2 --> F3[Time: 10-15 min]

    style A fill:#87CEEB
    style B1 fill:#90EE90
    style C1 fill:#FFD700
    style D1 fill:#FFA500
    style E1 fill:#FF6347
    style F1 fill:#9370DB
```

### Export Format Decision Tree

```mermaid
graph TD
    A{What Tool Will You Use<br/>For Exploitation?} --> B[Metasploit Framework]
    A --> C[Burp Suite Pro]
    A --> D[OWASP ZAP]
    A --> E[Nuclei Scanner]
    A --> F[SQLMap]
    A --> G[Custom Scripts]
    A --> H[Multiple Tools]

    B --> B1[Flag: --export-metasploit]
    B1 --> B2[Output: .rc file]
    B2 --> B3[Usage: msfconsole -r file.rc]

    C --> C1[Flag: --export-burp]
    C1 --> C2[Output: .xml file]
    C2 --> C3[Usage: Import in Burp]

    D --> D1[Flag: --export-zap]
    D1 --> D2[Output: .xml file]
    D2 --> D3[Usage: zap.sh -session file.xml]

    E --> E1[Flag: --export-nuclei]
    E1 --> E2[Output: .yaml template]
    E2 --> E3[Usage: nuclei -t template.yaml]

    F --> F1[Flag: --export-sqlmap]
    F1 --> F2[Output: .txt commands]
    F2 --> F3[Usage: Copy & execute]

    G --> G1[Flag: --generate-pocs]
    G1 --> G2[Output: .py scripts]
    G2 --> G3[Usage: python poc_*.py]

    H --> H1[Flags: All export options]
    H1 --> H2[Output: All formats]
    H2 --> H3[Usage: Pick what you need]

    style A fill:#87CEEB
    style H1 fill:#FFD700
```

### Rate Limiting Decision Tree

```mermaid
graph TD
    A{What's the Target<br/>Environment?} --> B[Production Site]
    A --> C[Staging/Test Server]
    A --> D[Local Development]
    A --> E[Unknown/First Scan]
    A --> F[Red Team Stealth Mode]

    B --> B1[Rate: 1.5 - 2.0 seconds]
    B1 --> B2[Flag: -r 2.0]
    B2 --> B3[Why: Avoid DoS, IDS detection]

    C --> C1[Rate: 0.5 - 1.0 seconds]
    C1 --> C2[Flag: -r 0.5]
    C2 --> C3[Why: Balance speed & safety]

    D --> D1[Rate: 0.1 - 0.3 seconds]
    D1 --> D2[Flag: -r 0.1]
    D2 --> D3[Why: Maximum speed]

    E --> E1[Rate: 1.0 - 1.5 seconds]
    E1 --> E2[Flag: -r 1.0 or default]
    E2 --> E3[Why: Safe default]

    F --> F1[Rate: 3.0 - 5.0 seconds]
    F1 --> F2[Flag: -r 3.0]
    F2 --> F3[Why: Mimic human browsing]

    style A fill:#87CEEB
    style B1 fill:#90EE90
    style D1 fill:#FFD700
    style F1 fill:#FF6347
```

---

## Module Interaction Diagrams

### WPScan API Integration

```mermaid
sequenceDiagram
    participant W as WADUH Scanner
    participant E as Enumeration Module
    participant A as WPScan API
    participant V as Vulnerability DB
    participant R as Report Generator

    W->>E: Start Enumeration
    E->>W: Found WordPress 6.1.1
    E->>W: Found Plugin: contact-form-7 v5.6
    E->>W: Found Theme: twentytwenty v2.1

    W->>A: Query WordPress 6.1.1 vulns
    A->>A: Check Database
    A->>W: Return 3 CVEs

    W->>A: Query contact-form-7 v5.6
    A->>A: Check Database
    A->>W: Return 2 vulnerabilities

    W->>A: Query twentytwenty v2.1
    A->>A: Check Database
    A->>W: Return 0 vulnerabilities

    W->>V: Store all vulnerabilities
    V->>R: Pass to Report Generator
    R->>W: Reports ready
```

### Webhook Notification Flow

```mermaid
sequenceDiagram
    participant S as Scanner
    participant A as Assessment Engine
    participant V as Vuln Database
    participant W as Webhook Module
    participant E as External Service

    S->>A: Run scan
    A->>V: Critical SQLi found!
    V->>V: Calculate CVSS: 9.1
    V->>W: Trigger webhook

    W->>W: Format notification
    Note over W: JSON payload with<br/>vulnerability details

    W->>E: POST to webhook URL
    E->>E: Process notification
    E->>W: 200 OK

    W->>S: Notification sent
    S->>S: Continue scanning

    A->>V: High severity XSS found!
    V->>V: Calculate CVSS: 7.4
    V->>W: Trigger webhook
    W->>E: POST to webhook URL
    E->>W: 200 OK
```

### Multi-Target Parallel Scanning

```mermaid
graph TD
    A[Target List File] --> B[Load Targets]
    B --> C{Parallel Count = 5}

    C --> D1[Thread 1: target1.com]
    C --> D2[Thread 2: target2.com]
    C --> D3[Thread 3: target3.com]
    C --> D4[Thread 4: target4.com]
    C --> D5[Thread 5: target5.com]

    D1 --> E1[Scan Process]
    D2 --> E2[Scan Process]
    D3 --> E3[Scan Process]
    D4 --> E4[Scan Process]
    D5 --> E5[Scan Process]

    E1 --> F1[Results 1]
    E2 --> F2[Results 2]
    E3 --> F3[Results 3]
    E4 --> F4[Results 4]
    E5 --> F5[Results 5]

    F1 --> G{More Targets?}
    F2 --> G
    F3 --> G
    F4 --> G
    F5 --> G

    G -->|Yes| H[Start Next Batch]
    G -->|No| I[Consolidate Results]

    H --> D1
    I --> J[Generate Summary Report]

    style C fill:#87CEEB
    style I fill:#90EE90
```

---

## Export Pipeline

### Complete Export Flow

```mermaid
graph TD
    A[Scan Complete] --> B[Vulnerability Database]
    B --> C{Export Flags Set?}

    C -->|--export-metasploit| D[Metasploit Generator]
    C -->|--export-sqlmap| E[SQLMap Generator]
    C -->|--export-nuclei| F[Nuclei Generator]
    C -->|--export-burp| G[Burp Suite Generator]
    C -->|--export-zap| H[ZAP Generator]
    C -->|--generate-pocs| I[PoC Script Generator]
    C -->|Default| J[Standard Report Generator]

    D --> D1[Generate .rc File]
    D1 --> D2[Include Exploit Modules]
    D2 --> D3[Add Payloads]
    D3 --> K[Output Directory]

    E --> E1[Extract SQLi Points]
    E1 --> E2[Generate Commands]
    E2 --> E3[Add Parameters]
    E3 --> K

    F --> F1[Create YAML Template]
    F1 --> F2[Add Matchers]
    F2 --> F3[Set Severity]
    F3 --> K

    G --> G1[Generate XML Structure]
    G1 --> G2[Add Scan Items]
    G2 --> G3[Format for Burp]
    G3 --> K

    H --> H1[Generate ZAP XML]
    H1 --> H2[Add Contexts]
    H2 --> H3[Configure Scan Policy]
    H3 --> K

    I --> I1[Create Python Scripts]
    I1 --> I2[Add Payloads]
    I2 --> I3[Include Documentation]
    I3 --> K

    J --> J1[Generate JSON Report]
    J --> J2[Generate TXT Report]
    J --> J3[Generate Exploitation Guide]
    J1 --> K
    J2 --> K
    J3 --> K

    K --> L{Webhook Configured?}
    L -->|Yes| M[Send Notification]
    L -->|No| N[Display Summary]
    M --> N

    style A fill:#87CEEB
    style K fill:#90EE90
    style N fill:#90EE90
```

### Report Generation Pipeline

```mermaid
graph LR
    A[Raw Findings] --> B[Categorization Engine]

    B --> C[Vulnerabilities]
    B --> D[Info Leaks]
    B --> E[Security Issues]
    B --> F[Plugin Data]
    B --> G[Theme Data]

    C --> H{CVSS Enabled?}
    H -->|Yes| I[Calculate Scores]
    H -->|No| J[Use Severity Tags]

    I --> K[Severity Sorting]
    J --> K

    K --> L[Critical]
    K --> M[High]
    K --> N[Medium]
    K --> O[Low]

    L --> P[JSON Formatter]
    M --> P
    N --> P
    O --> P
    D --> P
    E --> P
    F --> P
    G --> P

    P --> Q[JSON Report]
    P --> R[TXT Report]
    P --> S[Exploitation Guide]

    Q --> T[Output Files]
    R --> T
    S --> T

    style A fill:#87CEEB
    style T fill:#90EE90
```

---

## Performance Optimization Flow

### Rate Limiting Strategy

```mermaid
graph TD
    A[Request Queue] --> B{Check Rate Limit}
    B --> C[Get Current Time]
    C --> D{Time Since Last Request}

    D -->|< Rate Limit| E[Wait]
    D -->|>= Rate Limit| F[Send Request]

    E --> G[Calculate Wait Time]
    G --> H[Sleep]
    H --> F

    F --> I[Update Last Request Time]
    I --> J{More Requests?}

    J -->|Yes| B
    J -->|No| K[Queue Complete]

    style A fill:#87CEEB
    style K fill:#90EE90
```

### Thread Pool Management (Multi-Target)

```mermaid
graph TD
    A[Target List] --> B[Thread Pool Initialize]
    B --> C[Max Workers = Parallel Count]

    C --> D{For Each Target}
    D --> E{Free Worker Available?}

    E -->|Yes| F[Assign Target to Worker]
    E -->|No| G[Wait for Worker]

    G --> E

    F --> H[Worker: Execute Scan]
    H --> I[Worker: Generate Reports]
    I --> J[Worker: Mark Complete]

    J --> K{More Targets?}
    K -->|Yes| D
    K -->|No| L[Wait for All Workers]

    L --> M[All Scans Complete]

    style A fill:#87CEEB
    style M fill:#90EE90
```

---

## Error Handling Flow

```mermaid
graph TD
    A[Execute Request] --> B{Error Occurred?}

    B -->|Connection Error| C[Retry Logic]
    B -->|Timeout| D[Increase Timeout]
    B -->|SSL Error| E{--verify-ssl Set?}
    B -->|HTTP Error| F[Log Error Code]
    B -->|Success| G[Process Response]

    C --> C1{Retry Count < 3?}
    C1 -->|Yes| H[Wait & Retry]
    C1 -->|No| I[Mark Failed]

    D --> D1[Retry with Longer Timeout]

    E -->|Yes| E1[Certificate Validation Failed]
    E -->|No| E2[Skip Verification & Retry]

    F --> F1{Error Code}
    F1 -->|403/401| F2[Access Denied - Skip]
    F1 -->|404| F3[Not Found - Skip]
    F1 -->|500| F4[Server Error - Log]
    F1 -->|Other| F5[Unknown Error - Log]

    H --> A
    E2 --> A
    D1 --> A

    I --> J[Continue to Next Test]
    E1 --> J
    F2 --> J
    F3 --> J
    F4 --> J
    F5 --> J
    G --> J

    style A fill:#87CEEB
    style G fill:#90EE90
    style I fill:#FFB6C1
```

---

## Summary: Complete Scan Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                    WADUH SCAN LIFECYCLE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. INITIALIZATION                                              │
│     ├─ Parse Arguments                                          │
│     ├─ Validate Target URL                                      │
│     ├─ Initialize Scanner Object                                │
│     └─ Display Banner                                           │
│                                                                 │
│  2. RECONNAISSANCE (2-3 min)                                    │
│     ├─ Connection Test                                          │
│     ├─ Server Fingerprinting                                    │
│     ├─ SSL/TLS Analysis                                         │
│     └─ WordPress Detection                                      │
│                                                                 │
│  3. ENUMERATION (3-5 min)                                       │
│     ├─ WordPress Version (3 methods)                            │
│     ├─ Plugin Discovery                                         │
│     ├─ Theme Discovery                                          │
│     ├─ User Enumeration (3 methods)                             │
│     ├─ REST API Mapping                                         │
│     └─ WPScan API Lookups (if enabled)                          │
│                                                                 │
│  4. VULNERABILITY ASSESSMENT (5-15 min)                         │
│     ├─ Security Headers                                         │
│     ├─ Common Artifacts                                         │
│     ├─ Sensitive Files                                          │
│     ├─ Directory Listing                                        │
│     ├─ XMLRPC Testing                                           │
│     └─ Database Errors                                          │
│                                                                 │
│  5. ADVANCED TESTING (Optional, 10-20 min)                      │
│     ├─ XXE Injection                                            │
│     ├─ SSRF Testing                                             │
│     ├─ SQL Injection (3 types)                                  │
│     ├─ Authentication Bypass                                    │
│     ├─ CSRF Analysis                                            │
│     ├─ JWT Testing                                              │
│     ├─ SSTI Testing                                             │
│     ├─ Deserialization                                          │
│     ├─ Path Traversal                                           │
│     └─ Command Injection                                        │
│                                                                 │
│  6. SCORING & CLASSIFICATION (1-2 min)                          │
│     ├─ CVSS Score Calculation (if enabled)                      │
│     ├─ Severity Assignment                                      │
│     ├─ Confidence Rating                                        │
│     └─ Vulnerability Grouping                                   │
│                                                                 │
│  7. REPORT GENERATION (2-3 min)                                 │
│     ├─ JSON Report (structured data)                            │
│     ├─ TXT Report (human-readable)                              │
│     ├─ Exploitation Guide (step-by-step)                        │
│     └─ Endpoint Documentation                                   │
│                                                                 │
│  8. EXPORT GENERATION (Optional, 1-2 min)                       │
│     ├─ Metasploit RC File                                       │
│     ├─ SQLMap Commands                                          │
│     ├─ Nuclei Templates                                         │
│     ├─ Burp Suite XML                                           │
│     ├─ OWASP ZAP Session                                        │
│     └─ PoC Python Scripts                                       │
│                                                                 │
│  9. NOTIFICATIONS (Optional, < 1 min)                           │
│     ├─ Webhook Trigger                                          │
│     ├─ Slack/Discord/Teams                                      │
│     └─ Custom Endpoints                                         │
│                                                                 │
│  10. COMPLETION                                                 │
│      ├─ Display Summary                                         │
│      ├─ Show File Locations                                     │
│      └─ Exit Status                                             │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  Total Time Estimate:                                           │
│  • Basic Scan: 2-5 minutes                                      │
│  • Deep Scan: 10-15 minutes                                     │
│  • Advanced Scan: 20-30 minutes                                 │
│  • Multi-Target (10 sites, parallel=5): 10-15 minutes           │
└─────────────────────────────────────────────────────────────────┘
```

---

[⬅️ Back to Home](Home) | [➡️ Next: System Architecture](System-Architecture)
