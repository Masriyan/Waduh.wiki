# Installation Guide

Complete installation instructions for WADUH Scanner across all platforms.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Installation Methods](#installation-methods)
3. [Platform-Specific Instructions](#platform-specific-instructions)
4. [WPScan API Setup](#wpscan-api-setup)
5. [Verification](#verification)
6. [Troubleshooting Installation](#troubleshooting-installation)
7. [Docker Installation](#docker-installation)
8. [Virtual Environment Setup](#virtual-environment-setup)

---

## System Requirements

### Minimum Requirements

```
┌──────────────────────────────────────────────┐
│  Hardware Requirements                       │
├──────────────────────────────────────────────┤
│  CPU:      1 core (2+ recommended)           │
│  RAM:      512 MB (1 GB recommended)         │
│  Disk:     100 MB free space                 │
│  Network:  Internet connection required      │
└──────────────────────────────────────────────┘
```

### Software Requirements

| Component | Version | Required |
|-----------|---------|----------|
| **Python** | 3.8 or higher | ✅ Yes |
| **pip** | Latest | ✅ Yes |
| **Git** | Any recent version | ✅ Yes (for clone) |
| **requests** | 2.25.0+ | ✅ Yes |
| **colorama** | 0.4.0+ | ✅ Yes |
| **urllib3** | 1.26.0+ | ✅ Yes |

### Supported Operating Systems

```
✅ Linux (Ubuntu, Debian, CentOS, Fedora, Kali, etc.)
✅ macOS (10.14+)
✅ Windows (10/11, Windows Server)
✅ WSL (Windows Subsystem for Linux)
✅ Docker containers
✅ Cloud environments (AWS, GCP, Azure)
```

---

## Installation Methods

### Method 1: Quick Install (Recommended)

**One-line installation:**

```bash
# Linux/macOS
curl -sL https://raw.githubusercontent.com/Masriyan/Waduh/main/install.sh | bash

# Windows PowerShell
Invoke-WebRequest -Uri https://raw.githubusercontent.com/Masriyan/Waduh/main/install.ps1 | Invoke-Expression
```

---

### Method 2: Manual Installation

#### Step 1: Clone Repository

```bash
# Clone from GitHub
git clone https://github.com/Masriyan/Waduh.git

# Navigate to directory
cd Waduh

# Check current branch
git branch
```

#### Step 2: Install Dependencies

```bash
# Install required Python packages
pip install -r requirements.txt

# Or install individually
pip install requests colorama urllib3
```

#### Step 3: Verify Installation

```bash
# Check Python version
python --version
# Should show Python 3.8 or higher

# Test WADUH
python waduh_v3.py --help
```

---

### Method 3: Install with pip (Future)

```bash
# Once published to PyPI
pip install waduh-scanner

# Run from anywhere
waduh -u https://target.com
```

---

## Platform-Specific Instructions

### Linux Installation

#### Ubuntu/Debian

```bash
# Update package list
sudo apt update

# Install Python 3 and pip
sudo apt install python3 python3-pip git -y

# Clone WADUH
git clone https://github.com/Masriyan/Waduh.git
cd Waduh

# Install dependencies
pip3 install -r requirements.txt

# Create alias (optional)
echo "alias waduh='python3 $(pwd)/waduh_v3.py'" >> ~/.bashrc
source ~/.bashrc

# Test installation
waduh --help
```

#### Kali Linux

```bash
# Kali usually has Python pre-installed

# Clone repository
git clone https://github.com/Masriyan/Waduh.git
cd Waduh

# Install dependencies
pip3 install -r requirements.txt

# Add to tools menu (optional)
sudo ln -s $(pwd)/waduh_v3.py /usr/local/bin/waduh

# Run from anywhere
waduh --help
```

#### CentOS/RHEL/Fedora

```bash
# Install Python 3 and pip
sudo yum install python3 python3-pip git -y
# or for newer versions
sudo dnf install python3 python3-pip git -y

# Clone WADUH
git clone https://github.com/Masriyan/Waduh.git
cd Waduh

# Install dependencies
pip3 install -r requirements.txt

# Test
python3 waduh_v3.py --help
```

---

### macOS Installation

#### Using Homebrew (Recommended)

```bash
# Install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python 3
brew install python3 git

# Clone WADUH
git clone https://github.com/Masriyan/Waduh.git
cd Waduh

# Install dependencies
pip3 install -r requirements.txt

# Create alias (optional)
echo "alias waduh='python3 $(pwd)/waduh_v3.py'" >> ~/.zshrc
source ~/.zshrc

# Test
waduh --help
```

#### Manual macOS Installation

```bash
# Download Python from python.org
# Install Python 3.8+

# Clone repository
git clone https://github.com/Masriyan/Waduh.git
cd Waduh

# Install dependencies
pip3 install -r requirements.txt

# Run
python3 waduh_v3.py --help
```

---

### Windows Installation

#### Method 1: Using Git Bash

```bash
# Install Git for Windows from git-scm.com
# Install Python from python.org

# Clone repository
git clone https://github.com/Masriyan/Waduh.git
cd Waduh

# Install dependencies
pip install -r requirements.txt

# Run
python waduh_v3.py --help
```

#### Method 2: Using PowerShell

```powershell
# Install Python from python.org
# Install Git from git-scm.com

# Clone repository
git clone https://github.com/Masriyan/Waduh.git
Set-Location Waduh

# Install dependencies
pip install -r requirements.txt

# Run
python waduh_v3.py --help
```

#### Method 3: Using WSL (Recommended)

```bash
# Install WSL from Microsoft Store
# Install Ubuntu from Microsoft Store

# In WSL terminal
sudo apt update
sudo apt install python3 python3-pip git -y

# Clone repository
git clone https://github.com/Masriyan/Waduh.git
cd Waduh

# Install dependencies
pip3 install -r requirements.txt

# Run
python3 waduh_v3.py --help
```

---

## WPScan API Setup

### Step 1: Get Free API Token

1. Visit https://wpscan.com/api
2. Click "Sign Up" (FREE tier available)
3. Verify your email
4. Navigate to "Profile" → "API Token"
5. Copy your API token

### Step 2: Configure WADUH

#### Option 1: Environment Variable (Recommended)

**Linux/macOS:**
```bash
# Add to ~/.bashrc or ~/.zshrc
echo 'export WPSCAN_API_TOKEN="your-token-here"' >> ~/.bashrc
source ~/.bashrc

# Verify
echo $WPSCAN_API_TOKEN
```

**Windows PowerShell:**
```powershell
# Set environment variable
[Environment]::SetEnvironmentVariable("WPSCAN_API_TOKEN", "your-token-here", "User")

# Verify
$env:WPSCAN_API_TOKEN
```

**Windows CMD:**
```cmd
setx WPSCAN_API_TOKEN "your-token-here"
```

#### Option 2: Command Line Flag

```bash
python waduh_v3.py -u https://target.com --wpscan-token YOUR_TOKEN_HERE
```

#### Option 3: Configuration File (Future Feature)

```bash
# Create config file
mkdir -p ~/.config/waduh
echo "WPSCAN_API_TOKEN=your-token-here" > ~/.config/waduh/config
```

### Step 3: Verify WPScan Integration

```bash
# Run scan with API token
python waduh_v3.py -u https://wordpress.org --wpscan-token YOUR_TOKEN

# Look for this output:
# [+] WPScan API: Enabled
```

---

## Verification

### Quick Verification Checklist

```bash
# 1. Check Python version
python --version
# Output should be: Python 3.8.x or higher

# 2. Check pip
pip --version
# Should show pip version

# 3. Verify dependencies
pip show requests colorama urllib3
# Should show package information

# 4. Test WADUH
python waduh_v3.py --help
# Should show help menu

# 5. Test basic scan
python waduh_v3.py -u https://wordpress.org
# Should connect and scan
```

### Detailed Verification

```bash
# Test all components
python waduh_v3.py \
  -u https://wordpress.org \
  --wpscan-token YOUR_TOKEN \
  --export-nuclei \
  --generate-pocs \
  -o ./test_output \
  -v

# Check outputs
ls -la ./test_output/
# Should contain multiple report files
```

---

## Troubleshooting Installation

### Common Issues

#### Issue 1: Python Not Found

**Error:**
```
python: command not found
```

**Solution:**
```bash
# Try python3 instead
python3 waduh_v3.py --help

# Or create alias
alias python=python3

# Or install Python
sudo apt install python3  # Ubuntu/Debian
brew install python3      # macOS
# Download from python.org for Windows
```

---

#### Issue 2: pip Not Found

**Error:**
```
pip: command not found
```

**Solution:**
```bash
# Install pip
sudo apt install python3-pip  # Ubuntu/Debian
sudo yum install python3-pip  # CentOS/RHEL
brew install python3          # macOS (includes pip)

# Or use python -m pip
python3 -m pip install requests colorama urllib3
```

---

#### Issue 3: Permission Denied

**Error:**
```
PermissionError: [Errno 13] Permission denied
```

**Solution:**
```bash
# Option 1: Use --user flag
pip install --user requests colorama urllib3

# Option 2: Use virtual environment (recommended)
python3 -m venv waduh_env
source waduh_env/bin/activate  # Linux/macOS
waduh_env\Scripts\activate     # Windows
pip install -r requirements.txt

# Option 3: Use sudo (not recommended)
sudo pip install -r requirements.txt
```

---

#### Issue 4: SSL Certificate Error

**Error:**
```
SSL: CERTIFICATE_VERIFY_FAILED
```

**Solution:**
```bash
# Update certificates
pip install --upgrade certifi

# Or install certificates (macOS)
/Applications/Python\ 3.x/Install\ Certificates.command

# Or temporarily disable SSL verification
python waduh_v3.py -u https://target.com --verify-ssl
```

---

#### Issue 5: Module Not Found

**Error:**
```
ModuleNotFoundError: No module named 'requests'
```

**Solution:**
```bash
# Install missing module
pip install requests

# Or install all requirements
pip install -r requirements.txt

# Check installed packages
pip list
```

---

#### Issue 6: Git Clone Failed

**Error:**
```
fatal: unable to access 'https://github.com/...': Could not resolve host
```

**Solution:**
```bash
# Check internet connection
ping github.com

# Try HTTPS instead of SSH
git clone https://github.com/Masriyan/Waduh.git

# Or download ZIP manually
wget https://github.com/Masriyan/Waduh/archive/main.zip
unzip main.zip
cd Waduh-main
```

---

## Docker Installation

### Quick Docker Setup

```bash
# Pull pre-built image (when available)
docker pull masriyan/waduh:latest

# Run WADUH in container
docker run -it --rm masriyan/waduh -u https://target.com
```

### Build Docker Image

**Create Dockerfile:**

```dockerfile
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Install dependencies
RUN apt-get update && \
    apt-get install -y git && \
    rm -rf /var/lib/apt/lists/*

# Clone repository
RUN git clone https://github.com/Masriyan/Waduh.git .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Set environment variable for WPScan token
ENV WPSCAN_API_TOKEN=""

# Entry point
ENTRYPOINT ["python", "waduh_v3.py"]
CMD ["--help"]
```

**Build and Run:**

```bash
# Build image
docker build -t waduh:latest .

# Run basic scan
docker run -it --rm waduh:latest -u https://target.com

# Run with WPScan token
docker run -it --rm \
  -e WPSCAN_API_TOKEN=your-token \
  waduh:latest -u https://target.com --deep

# Run with output directory mounted
docker run -it --rm \
  -v $(pwd)/results:/app/results \
  waduh:latest -u https://target.com -o /app/results

# Run with all options
docker run -it --rm \
  -e WPSCAN_API_TOKEN=your-token \
  -v $(pwd)/results:/app/results \
  waduh:latest \
  -u https://target.com \
  --deep \
  --advanced \
  --export-metasploit \
  -o /app/results
```

### Docker Compose Setup

**docker-compose.yml:**

```yaml
version: '3.8'

services:
  waduh:
    build: .
    image: waduh:latest
    container_name: waduh-scanner
    environment:
      - WPSCAN_API_TOKEN=${WPSCAN_API_TOKEN}
    volumes:
      - ./results:/app/results
    command: |
      -u ${TARGET_URL}
      --deep
      --wpscan-token ${WPSCAN_API_TOKEN}
      -o /app/results
```

**.env file:**

```bash
WPSCAN_API_TOKEN=your-token-here
TARGET_URL=https://target.com
```

**Run with Docker Compose:**

```bash
# Start scan
docker-compose up

# Run in background
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

---

## Virtual Environment Setup

### Why Use Virtual Environment?

```
✅ Isolated Python packages
✅ No system-wide installations
✅ Easy dependency management
✅ Multiple Python versions support
✅ Clean uninstallation
```

### Setup with venv

```bash
# Create virtual environment
python3 -m venv waduh_env

# Activate (Linux/macOS)
source waduh_env/bin/activate

# Activate (Windows)
waduh_env\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Verify
which python  # Should show path to waduh_env

# Run WADUH
python waduh_v3.py --help

# Deactivate when done
deactivate
```

### Setup with conda

```bash
# Create conda environment
conda create -n waduh python=3.11

# Activate
conda activate waduh

# Install dependencies
pip install -r requirements.txt

# Run WADUH
python waduh_v3.py --help

# Deactivate
conda deactivate
```

---

## Post-Installation Setup

### 1. Create Alias (Optional)

**Linux/macOS:**
```bash
# Add to ~/.bashrc or ~/.zshrc
echo "alias waduh='python3 /path/to/Waduh/waduh_v3.py'" >> ~/.bashrc
source ~/.bashrc

# Now run with:
waduh -u https://target.com
```

**Windows PowerShell:**
```powershell
# Add to PowerShell profile
echo "function waduh { python C:\path\to\Waduh\waduh_v3.py @args }" >> $PROFILE

# Now run with:
waduh -u https://target.com
```

### 2. Create Output Directory

```bash
# Create default output directory
mkdir -p ~/waduh_scans

# Use in scans
python waduh_v3.py -u https://target.com -o ~/waduh_scans
```

### 3. Configure Webhooks (Optional)

```bash
# Set webhook environment variable
export WADUH_WEBHOOK="https://hooks.slack.com/your/webhook"

# Or add to scan command
python waduh_v3.py -u https://target.com --webhook $WADUH_WEBHOOK
```

### 4. Update WADUH

```bash
# Navigate to WADUH directory
cd Waduh

# Pull latest changes
git pull origin main

# Update dependencies
pip install --upgrade -r requirements.txt

# Verify update
python waduh_v3.py --help
```

---

## Upgrade Guide

### Upgrading from v2.x to v3.0

```bash
# Backup old version
cp -r Waduh Waduh_v2_backup

# Pull latest version
cd Waduh
git pull origin main

# Install new dependencies
pip install --upgrade -r requirements.txt

# Check changelog
cat CHANGELOG.md

# Test new features
python waduh_v3.py --advanced --help
```

### Breaking Changes in v3.0

- New `--advanced` flag replaces multiple individual flags
- New export formats added
- API changes for programmatic use
- New dependencies required

---

## Uninstallation

### Remove WADUH

```bash
# Delete directory
rm -rf Waduh

# Remove alias
# Edit ~/.bashrc or ~/.zshrc and remove waduh alias

# Remove virtual environment (if used)
rm -rf waduh_env

# Uninstall dependencies (optional, may affect other tools)
pip uninstall requests colorama urllib3
```

---

## Next Steps

After successful installation:

1. 📖 Read [Quick Start Tutorial](Quick-Start-Tutorial)
2. 🎯 Try [Scenario Walkthroughs](Scenario-Walkthroughs)
3. 🔍 Explore [Scanning Methodology](Scanning-Methodology)
4. 🚀 Check [Advanced Testing Modules](Advanced-Testing-Modules)

---

**Need Help?**

- 🐛 [Report Installation Issues](https://github.com/Masriyan/Waduh/issues)
- 💬 [Join Discussions](https://github.com/Masriyan/Waduh/discussions)
- 📧 Contact repository maintainers

[⬅️ Back to Home](Home) | [➡️ Next: Quick Start Tutorial](Quick-Start-Tutorial)
