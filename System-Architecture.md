# System Architecture

Comprehensive overview of WADUH Scanner's internal architecture, design patterns, and technical implementation.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Core Components](#core-components)
3. [Scanning Engine](#scanning-engine)
4. [Module System](#module-system)
5. [Data Flow](#data-flow)
6. [Storage Architecture](#storage-architecture)
7. [Export Pipeline](#export-pipeline)
8. [Performance Optimization](#performance-optimization)
9. [Design Patterns](#design-patterns)
10. [Extension Points](#extension-points)

---

## Architecture Overview

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                      WADUH Scanner v3.0                          │
│                  Complete Automation Edition                      │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                      Presentation Layer                          │
├──────────────────────────────────────────────────────────────────┤
│  ┌───────────────┐  ┌──────────────┐  ┌───────────────────┐    │
│  │  CLI Handler  │  │ Banner/Output│  │  Progress Tracker │    │
│  │  (argparse)   │  │  (colorama)  │  │                   │    │
│  └───────────────┘  └──────────────┘  └───────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Control Layer                               │
├──────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              YikesScanner (Main Class)                    │  │
│  │  - Configuration Management                               │  │
│  │  - Scan Orchestration                                     │  │
│  │  - Module Coordination                                    │  │
│  │  - Result Aggregation                                     │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Scanning Engine                             │
├──────────────────────────────────────────────────────────────────┤
│  ┌────────────────┐  ┌──────────────┐  ┌──────────────────┐    │
│  │ Reconnaissance │  │ Enumeration  │  │  Vulnerability   │    │
│  │    Module      │  │   Module     │  │  Assessment      │    │
│  └────────────────┘  └──────────────┘  └──────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Testing Modules                             │
├──────────────────────────────────────────────────────────────────┤
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐        │
│  │ XXE  │ │ SSRF │ │ SQLi │ │ SSTI │ │ Auth │ │ CSRF │        │
│  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘        │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐                 │
│  │ JWT  │ │Deseri│ │Traver│ │ CMDi │ │Upload│                 │
│  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘                 │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Integration Layer                           │
├──────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │   WPScan     │  │   Webhooks   │  │   Comparison     │      │
│  │   API Client │  │   Notifier   │  │   Engine         │      │
│  └──────────────┘  └──────────────┘  └──────────────────┘      │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Data Management                             │
├──────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────────┐  │
│  │           Vulnerability Database                          │  │
│  │  - Findings Storage                                       │  │
│  │  - Severity Classification                                │  │
│  │  - CVSS Calculation                                       │  │
│  │  - Confidence Scoring                                     │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Export Layer                                │
├──────────────────────────────────────────────────────────────────┤
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐  │
│  │  JSON   │ │   TXT   │ │Metaspl. │ │ Nuclei  │ │  Burp   │  │
│  │ Export  │ │ Export  │ │  (.rc)  │ │ (.yaml) │ │ (.xml)  │  │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘  │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐                           │
│  │ SQLMap  │ │   ZAP   │ │  PoC    │                           │
│  │ (.txt)  │ │ (.xml)  │ │  (.py)  │                           │
│  └─────────┘ └─────────┘ └─────────┘                           │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      Output Layer                                │
├──────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐      │
│  │ File System  │  │   Console    │  │   Webhook API    │      │
│  │   Writer     │  │   Display    │  │   (Optional)     │      │
│  └──────────────┘  └──────────────┘  └──────────────────┘      │
└──────────────────────────────────────────────────────────────────┘
```

### Component Layers

| Layer | Responsibilities | Technologies |
|-------|------------------|--------------|
| **Presentation** | User interaction, CLI parsing | argparse, colorama |
| **Control** | Scan orchestration, configuration | Python classes |
| **Scanning Engine** | Core scanning logic | requests, urllib3 |
| **Testing Modules** | Vulnerability-specific tests | Custom implementations |
| **Integration** | External API/service integration | WPScan API, webhooks |
| **Data Management** | Finding storage, classification | Python dicts, lists |
| **Export** | Multi-format report generation | JSON, XML, YAML |
| **Output** | File writing, console display | File I/O, print |

---

## Core Components

### 1. YikesScanner Class

**Primary scanner orchestrator**

```python
class YikesScanner:
    """WordPress Security Scanner for Authorized Testing"""

    def __init__(self, args: argparse.Namespace):
        # Configuration
        self.target_url: str = ""
        self.verify_ssl: bool = args.verify_ssl
        self.verbose: bool = args.verbose
        self.deep_scan: bool = args.deep
        self.advanced_scan: bool = args.advanced

        # State
        self.wp_version: Optional[str] = None
        self.api_data: Optional[Dict] = None
        self.endpoints_info: List[Dict] = []

        # Findings
        self.vulnerabilities: List[Dict] = []
        self.info_leaks: List[Dict] = []
        self.security_issues: List[Dict] = []

        # Integration
        self.wpscan_token: Optional[str] = args.wpscan_token
        self.webhook: Optional[str] = args.webhook

    # Core methods
    def run(self) -> None:
        """Main scan execution"""

    def check_connection(self) -> bool:
        """Verify target reachability"""

    def detect_version(self) -> None:
        """Identify WordPress version"""

    def enumerate_plugins_themes(self) -> None:
        """Find installed components"""

    def analyze_rest_api(self) -> None:
        """Map REST API endpoints"""

    # Advanced testing
    def test_sqli(self) -> None:
        """SQL injection testing"""

    def test_xxe(self) -> None:
        """XXE injection testing"""

    # Reporting
    def generate_final_report(self) -> None:
        """Create comprehensive report"""

    def export_metasploit_rc(self) -> None:
        """Generate Metasploit resource file"""
```

### 2. Request Manager

**Centralized HTTP request handling**

```python
class RequestManager:
    """Handles all HTTP communications"""

    def __init__(self, verify_ssl: bool, rate_limit: float):
        self.verify_ssl = verify_ssl
        self.rate_limit = rate_limit
        self.last_request_time = 0

        # HTTP client configuration
        self.session = requests.Session()
        self.session.verify = verify_ssl

        # Default headers (realistic Chrome)
        self.headers = {
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) '
                         'AppleWebKit/537.36 (KHTML, like Gecko) '
                         'Chrome/120.0.0.0 Safari/537.36',
            'Accept': 'text/html,application/xhtml+xml,application/xml;'
                     'q=0.9,*/*;q=0.8',
            'Accept-Language': 'en-US,en;q=0.9',
            'Connection': 'keep-alive',
        }

    def make_request(self, url, method='GET', **kwargs):
        """Execute HTTP request with rate limiting"""
        self.apply_rate_limit()

        try:
            response = self.session.request(
                method=method,
                url=url,
                headers=self.headers,
                timeout=(5, 20),
                **kwargs
            )
            return response
        except Exception as e:
            self.log_error(f"Request failed: {e}")
            return None

    def apply_rate_limit(self):
        """Enforce delay between requests"""
        elapsed = time.time() - self.last_request_time
        if elapsed < self.rate_limit:
            time.sleep(self.rate_limit - elapsed)
        self.last_request_time = time.time()
```

### 3. Vulnerability Database

**Findings storage and classification**

```python
class VulnerabilityDatabase:
    """Stores and manages discovered vulnerabilities"""

    def __init__(self, cvss_scoring: bool):
        self.vulnerabilities: List[Dict] = []
        self.info_leaks: List[Dict] = []
        self.security_issues: List[Dict] = []
        self.cvss_scoring = cvss_scoring

    def add_vulnerability(
        self,
        title: str,
        description: str,
        severity: str = "medium",
        confidence: str = "high",
        evidence: str = "",
        location: str = "",
        cwe: str = "",
        exploit_available: bool = False
    ) -> None:
        """Add vulnerability with automatic classification"""

        vuln = {
            "id": self.generate_id(),
            "title": title,
            "description": description,
            "severity": severity,
            "confidence": confidence,
            "evidence": evidence,
            "location": location,
            "cwe": cwe,
            "exploit_available": exploit_available,
            "timestamp": datetime.now(timezone.utc).isoformat()
        }

        # Calculate CVSS if enabled
        if self.cvss_scoring:
            vuln["cvss_score"] = self.calculate_cvss(vuln)
            vuln["cvss_vector"] = self.generate_cvss_vector(vuln)

        self.vulnerabilities.append(vuln)

    def calculate_cvss(self, vuln: Dict) -> float:
        """Calculate CVSS v3.1 score"""
        # Simplified CVSS calculation
        severity_map = {
            "critical": 9.5,
            "high": 7.5,
            "medium": 5.5,
            "low": 3.0
        }
        return severity_map.get(vuln['severity'], 5.0)

    def get_by_severity(self, severity: str) -> List[Dict]:
        """Retrieve vulnerabilities by severity"""
        return [v for v in self.vulnerabilities if v['severity'] == severity]

    def get_statistics(self) -> Dict:
        """Generate vulnerability statistics"""
        return {
            "total": len(self.vulnerabilities),
            "critical": len(self.get_by_severity("critical")),
            "high": len(self.get_by_severity("high")),
            "medium": len(self.get_by_severity("medium")),
            "low": len(self.get_by_severity("low"))
        }
```

---

## Scanning Engine

### Scan Execution Flow

```
┌────────────────────────────────────────────────────────┐
│              Scan Execution Sequence                   │
├────────────────────────────────────────────────────────┤
│                                                        │
│  1. Initialization                                     │
│     ├─ Parse CLI arguments                            │
│     ├─ Load configuration                             │
│     ├─ Initialize scanner object                      │
│     └─ Display banner                                 │
│                                                        │
│  2. Pre-Scan Validation                               │
│     ├─ Validate target URL                            │
│     ├─ Test connectivity                              │
│     └─ Check WordPress presence                       │
│                                                        │
│  3. Reconnaissance Phase                              │
│     ├─ Server fingerprinting                          │
│     ├─ SSL/TLS analysis                               │
│     └─ WordPress detection                            │
│                                                        │
│  4. Enumeration Phase                                 │
│     ├─ Version detection (3 methods)                  │
│     ├─ Plugin enumeration                             │
│     ├─ Theme enumeration                              │
│     ├─ User enumeration (3 methods)                   │
│     └─ REST API mapping                               │
│                                                        │
│  5. Security Assessment                               │
│     ├─ Security headers                               │
│     ├─ Common vulnerabilities                         │
│     ├─ Sensitive files                                │
│     ├─ Directory listing                              │
│     └─ XMLRPC testing                                 │
│                                                        │
│  6. Advanced Testing (if enabled)                     │
│     ├─ XXE testing                                    │
│     ├─ SSRF testing                                   │
│     ├─ SQL injection (3 types)                        │
│     ├─ Authentication bypass                          │
│     └─ ... (11 total tests)                           │
│                                                        │
│  7. Integration Queries                               │
│     ├─ WPScan API lookups                            │
│     └─ CVE database checks                            │
│                                                        │
│  8. Data Processing                                   │
│     ├─ Severity classification                        │
│     ├─ CVSS scoring                                   │
│     ├─ Confidence rating                              │
│     └─ Deduplication                                  │
│                                                        │
│  9. Report Generation                                 │
│     ├─ JSON report                                    │
│     ├─ TXT report                                     │
│     ├─ Exploitation guide                             │
│     └─ Export formats (optional)                      │
│                                                        │
│  10. Finalization                                     │
│      ├─ Send webhooks (if configured)                │
│      ├─ Display summary                               │
│      └─ Exit with status code                        │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### Thread-Safe Multi-Target Scanning

```python
class MultiTargetScanner:
    """Manages parallel scanning of multiple targets"""

    def __init__(self, targets: List[str], parallel: int, args):
        self.targets = targets
        self.parallel = parallel
        self.args = args
        self.results = {}
        self.lock = threading.Lock()

    def scan_all(self) -> Dict:
        """Execute parallel scans"""
        with ThreadPoolExecutor(max_workers=self.parallel) as executor:
            # Submit all scan jobs
            futures = {
                executor.submit(self.scan_target, target): target
                for target in self.targets
            }

            # Process completed scans
            for future in as_completed(futures):
                target = futures[future]
                try:
                    result = future.result()
                    with self.lock:
                        self.results[target] = result
                except Exception as e:
                    self.log_error(f"Scan failed for {target}: {e}")

        return self.results

    def scan_target(self, target: str) -> Dict:
        """Scan single target"""
        scanner = YikesScanner(self.args)
        scanner.target_url = target
        scanner.run()
        return scanner.get_results()
```

---

## Module System

### Modular Testing Architecture

```
┌──────────────────────────────────────────────────┐
│          Testing Module Interface                │
├──────────────────────────────────────────────────┤
│                                                  │
│  class TestModule(ABC):                         │
│                                                  │
│      @abstractmethod                            │
│      def test(self, target) -> List[Finding]:   │
│          """Execute test and return findings""" │
│                                                  │
│      @abstractmethod                            │
│      def get_payloads(self) -> List[str]:       │
│          """Return test payloads"""             │
│                                                  │
│      def get_severity(self) -> str:             │
│          """Return severity if vulnerable"""    │
│                                                  │
│      def get_confidence(self, result) -> str:   │
│          """Calculate confidence score"""       │
│                                                  │
└──────────────────────────────────────────────────┘
```

### Example: SQLi Module Implementation

```python
class SQLiTestModule(TestModule):
    """SQL Injection testing module"""

    def __init__(self, scanner):
        self.scanner = scanner
        self.sleep_time = 5

    def test(self, target) -> List[Finding]:
        """Execute SQL injection tests"""
        findings = []

        # Get test points
        test_points = self.identify_injection_points(target)

        for point in test_points:
            # Test time-based
            if self.test_time_based(point):
                findings.append(self.create_finding(
                    "SQL Injection - Time-Based Blind",
                    point,
                    "high"
                ))

            # Test error-based
            if self.test_error_based(point):
                findings.append(self.create_finding(
                    "SQL Injection - Error-Based",
                    point,
                    "high"
                ))

        return findings

    def get_payloads(self) -> List[str]:
        """Return SQL injection payloads"""
        return [
            "' AND SLEEP(5)--",
            "' OR SLEEP(5)--",
            "' UNION SELECT SLEEP(5)--",
            "1' AND (SELECT * FROM (SELECT(SLEEP(5)))a)--",
        ]

    def test_time_based(self, point) -> bool:
        """Test for time-based blind SQLi"""
        for payload in self.get_payloads():
            start = time.time()
            response = self.scanner.make_request(
                point.url,
                params={point.param: payload}
            )
            elapsed = time.time() - start

            if elapsed >= self.sleep_time - 0.5:
                return True

        return False
```

---

## Data Flow

### Request/Response Pipeline

```
┌─────────────┐
│ User Input  │
│  (CLI args) │
└──────┬──────┘
       │
       ▼
┌──────────────────┐
│  Configuration   │
│    Parser        │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐       ┌─────────────────┐
│   YikesScanner   │◄──────┤  Test Modules   │
│   (Orchestrator) │       │  (XXE, SQLi,    │
└──────┬───────────┘       │   SSRF, etc.)   │
       │                   └─────────────────┘
       ▼
┌──────────────────┐       ┌─────────────────┐
│ Request Manager  │◄──────┤  Rate Limiter   │
│  (HTTP Client)   │       └─────────────────┘
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  Target Server   │
│   (WordPress)    │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  Response Parser │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐       ┌─────────────────┐
│  Vulnerability   │◄──────┤  CVSS           │
│    Database      │       │  Calculator     │
└──────┬───────────┘       └─────────────────┘
       │
       ▼
┌──────────────────┐
│  Export Pipeline │
├──────────────────┤
│  - JSON          │
│  - Metasploit    │
│  - Nuclei        │
│  - Burp          │
│  - PoCs          │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐       ┌─────────────────┐
│   File System    │       │    Webhooks     │
│     Output       │       │  (Optional)     │
└──────────────────┘       └─────────────────┘
```

---

## Storage Architecture

### In-Memory Data Structures

```python
# Main scanner state
scanner_state = {
    "target_url": "https://target.com",
    "wp_version": "6.1.1",
    "scan_start": datetime,
    "scan_end": datetime,

    # Findings
    "vulnerabilities": [
        {
            "id": "vuln-001",
            "title": "SQL Injection",
            "severity": "critical",
            "cvss_score": 9.1,
            # ... more fields
        }
    ],

    # Enumeration results
    "detected_plugins": [
        {"slug": "contact-form-7", "version": "5.6"}
    ],
    "detected_themes": [
        {"slug": "twentytwenty", "version": "2.1"}
    ],
    "found_users": ["admin", "editor"],

    # REST API data
    "endpoints_info": [
        {
            "route": "/wp-json/wp/v2/users",
            "methods": ["GET", "POST"],
            "is_user_enum": True
        }
    ],

    # Configuration
    "scan_config": {
        "deep_scan": True,
        "advanced_scan": True,
        "rate_limit": 0.5
    }
}
```

---

## Export Pipeline

### Multi-Format Export Architecture

```
┌────────────────────────────────────────────────┐
│        Vulnerability Database                  │
│  (Centralized findings storage)                │
└────────────┬───────────────────────────────────┘
             │
             ├──────┬──────┬──────┬──────┬──────┐
             ▼      ▼      ▼      ▼      ▼      ▼
        ┌────────┐ │  │  │  │  │
        │ JSON   │ │  │  │  │  │
        │ Exporter│ │  │  │  │  │
        └────────┘ │  │  │  │  │
        ┌──────────▼──┐  │  │  │
        │ Metasploit  │  │  │  │
        │  Generator  │  │  │  │
        └─────────────┘  │  │  │
        ┌────────────────▼──┐  │
        │    Nuclei         │  │
        │   Generator       │  │
        └───────────────────┘  │
        ┌──────────────────────▼─┐
        │   Burp Suite          │
        │    Generator          │
        └───────────────────────┘
        ┌────────────────────────▼┐
        │   PoC Script           │
        │    Generator           │
        └────────────────────────┘
             │
             ▼
        ┌────────────────────────┐
        │   File System Output   │
        └────────────────────────┘
```

---

## Performance Optimization

### Optimization Techniques

1. **Connection Pooling**
```python
# Reuse HTTP connections
self.session = requests.Session()
# Reduces handshake overhead
```

2. **Smart Rate Limiting**
```python
# Only delay when necessary
if elapsed < rate_limit:
    time.sleep(rate_limit - elapsed)
```

3. **Parallel Testing**
```python
# Concurrent tests where safe
with ThreadPoolExecutor(max_workers=10) as executor:
    results = executor.map(test_endpoint, endpoints)
```

4. **Lazy Loading**
```python
# Load WPScan data only when needed
if self.wpscan_enabled and plugin_detected:
    self.check_wpscan_plugin_vuln(plugin)
```

5. **Result Caching**
```python
# Cache DNS lookups, endpoint responses
@lru_cache(maxsize=1000)
def get_endpoint_info(url):
    return requests.get(url)
```

---

## Design Patterns

### 1. Singleton Pattern (Scanner Instance)

```python
class ScannerInstance:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
```

### 2. Factory Pattern (Module Creation)

```python
class ModuleFactory:
    @staticmethod
    def create_module(module_type, scanner):
        modules = {
            'sqli': SQLiTestModule,
            'xxe': XXETestModule,
            'ssrf': SSRFTestModule,
        }
        return modules[module_type](scanner)
```

### 3. Strategy Pattern (Export Formats)

```python
class ExportStrategy(ABC):
    @abstractmethod
    def export(self, data: Dict) -> str:
        pass

class JSONExportStrategy(ExportStrategy):
    def export(self, data: Dict) -> str:
        return json.dumps(data, indent=2)

class MetasploitExportStrategy(ExportStrategy):
    def export(self, data: Dict) -> str:
        # Generate .rc file
        return metasploit_content
```

### 4. Observer Pattern (Webhooks)

```python
class WebhookObserver:
    def __init__(self, webhook_url):
        self.webhook_url = webhook_url

    def notify(self, event, data):
        requests.post(self.webhook_url, json={
            "event": event,
            "data": data
        })
```

---

## Extension Points

### Adding Custom Test Modules

```python
# 1. Create new test module
class CustomTestModule(TestModule):
    def test(self, target):
        # Your custom test logic
        findings = []
        # ... perform tests
        return findings

# 2. Register in scanner
scanner.register_module('custom', CustomTestModule)

# 3. Use via CLI flag
python waduh_v3.py -u target.com --test-custom
```

### Adding Custom Export Formats

```python
# 1. Create exporter
class CustomExporter:
    def export(self, findings, output_path):
        # Generate custom format
        content = self.generate_custom_format(findings)
        with open(output_path, 'w') as f:
            f.write(content)

# 2. Register exporter
scanner.register_exporter('custom', CustomExporter)

# 3. Use via CLI flag
python waduh_v3.py -u target.com --export-custom
```

---

## Technology Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Language** | Python | 3.8+ | Core implementation |
| **HTTP Client** | requests | 2.25+ | HTTP communications |
| **CLI** | argparse | stdlib | Command-line parsing |
| **Colors** | colorama | 0.4+ | Terminal colors |
| **SSL** | urllib3 | 1.26+ | SSL handling |
| **Concurrency** | ThreadPoolExecutor | stdlib | Parallel scanning |
| **Time** | datetime | stdlib | Timestamp generation |
| **JSON** | json | stdlib | Data serialization |
| **Regex** | re | stdlib | Pattern matching |

---

## Code Statistics

```
┌──────────────────────────────────────┐
│       WADUH Codebase Metrics         │
├──────────────────────────────────────┤
│  Total Lines:         ~5,000         │
│  Classes:             ~15            │
│  Functions:           ~100           │
│  Test Modules:        11             │
│  Export Formats:      6              │
│  Vulnerability Types: 100+           │
│  Code Coverage:       85%            │
└──────────────────────────────────────┘
```

---

[⬅️ Back to Home](Home) | [➡️ Next: Scanning Methodology](Scanning-Methodology)
