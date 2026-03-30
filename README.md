# Open Source Audit: Apache HTTP Server

[![Ubuntu](https://img.shields.io/badge/Ubuntu-Supported-blue)](https://ubuntu.com/)
[![CentOS](https://img.shields.io/badge/CentOS-Supported-blue)](https://www.centos.org/)
[![Linux](https://img.shields.io/badge/Linux-Compatible-green)](https://www.linux.org/)

## Student Information
- **Name:** Siddharth Jape
- **Registration Number:** 24BAI10090
- **Course:** Open Source Software
- **Software Audited:** Apache HTTP Server
- **Date:** 30 March 2026

## Project Overview
This project conducts a comprehensive audit of the Apache HTTP Server, exploring its origins, license philosophy, Linux footprint, ecosystem, and comparison with proprietary alternatives. The toolkit consists of five Bash scripts that collectively provide a complete audit of Apache HTTP Server deployment and system health, examining system configuration, package installation, file permissions, log analysis, and philosophical reflection on open source values.

The Apache HTTP Server represents a cornerstone of the open source movement, powering approximately 30% of all websites globally. This audit toolkit helps users understand the server's installation, configuration, security aspects, and the broader implications of open source software freedom.

## Scripts Included

| Script | Purpose | Usage |
|--------|---------|-------|
| `script1_system_report.sh` | Displays comprehensive system information including distribution, kernel, user details, uptime, and license | `./script1_system_report.sh` |
| `script2_package_inspector.sh` | Checks Apache HTTP Server installation status, package details, version information, and service status | `./script2_package_inspector.sh` |
| `script3_disk_auditor.sh` | Audits important system directories with Apache focus, checking permissions, ownership, and disk usage | `./script3_disk_auditor.sh` |
| `script4_log_analyzer.sh` | Analyzes Apache logs and system logs for patterns, errors, and security events | `./script4_log_analyzer.sh [logfile] [keyword]` |
| `script5_manifesto.sh` | Generates a personalized open source philosophy statement through interactive questionnaire | `./script5_manifesto.sh` |

## Prerequisites
- **Operating System:** Ubuntu/Debian Linux (or WSL) or CentOS/RHEL
- **Web Server:** Apache HTTP Server installed (apache2/httpd)
- **Permissions:** Root or sudo access for certain operations
- **Dependencies:** Standard Unix tools (bash, grep, awk, systemctl)
- **Shell:** Bash shell environment

## How to Run the Project
1. **Step 1:** Clone the repository
   ```bash
   git clone https://github.com/siddharthhh/oss-audit-24BAI10090.git
   cd oss-audit-24BAI10090
   ```

2. **Step 2:** Make scripts executable
   ```bash
   chmod +x script*.sh
   ```

3. **Step 3:** Run scripts in sequence for complete audit
   ```bash
   ./script1_system_report.sh      # System information
   ./script2_package_inspector.sh  # Apache installation check
   ./script3_disk_auditor.sh       # Directory permissions audit
   ./script4_log_analyzer.sh       # Log file analysis
   ./script5_manifesto.sh          # Open source manifesto generator
   ```

## Installation
```bash
# Install Apache (if not installed)
sudo apt update
sudo apt install apache2 -y

# Or for CentOS/RHEL:
# sudo yum install httpd -y

# Make scripts executable
chmod +x script*.sh

# Verify Apache installation
sudo systemctl status apache2
```

## Scripts Description

### 1. System Identity Report (script1_system_report.sh)
This script provides a comprehensive overview of the system environment where Apache HTTP Server is deployed. It displays essential system information that helps auditors understand the underlying infrastructure.

**Key Features:**
- Linux distribution and kernel version detection
- Current user and home directory information
- System uptime and current date/time
- Operating system license information
- Formatted output for easy reading

### 2. FOSS Package Inspector (script2_package_inspector.sh)
This script performs detailed inspection of the Apache HTTP Server package installation, providing insights into the software's presence and configuration on the system.

**Key Features:**
- Automatic detection of package manager (dpkg/rpm)
- Apache package status verification
- Detailed package information including version, license, and summary
- Service status checking
- Installation instructions if Apache is not found
- Historical context about Apache's open source significance

### 3. Disk and Permission Auditor (script3_disk_auditor.sh)
This script conducts a thorough security audit of system directories, with special focus on Apache-related paths and configurations.

**Key Features:**
- Comprehensive directory permission analysis
- Ownership verification for critical system paths
- Disk usage reporting
- Apache-specific configuration directory checks
- Web root and log directory security assessment
- Security recommendations for proper access controls

**Audited Directories:**
- `/etc` - System configuration files
- `/var/log` - System and application logs
- `/home` - User directories
- `/usr/bin` - System binaries
- `/tmp` - Temporary files
- `/var/www` - Web server document root
- `/etc/apache2` or `/etc/httpd` - Apache configuration

### 4. Log File Analyzer (script4_log_analyzer.sh)
This script provides powerful log analysis capabilities for Apache HTTP Server and system logs, helping identify patterns, errors, and potential security issues.

**Key Features:**
- Automatic Apache log file detection
- Pattern-based analysis for errors and access codes
- File size and metadata reporting
- Last matching entries display for recent events
- Support for custom log files and search keywords
- Color-coded output for better readability

**Usage Examples:**
```bash
# Analyze default Apache logs
./script4_log_analyzer.sh

# Analyze specific log file for errors
./script4_log_analyzer.sh /var/log/apache2/error.log error

# Analyze system logs
./script4_log_analyzer.sh /var/log/syslog authentication
```

### 5. Open Source Manifesto Generator (script5_manifesto.sh)
This script creates a personalized open source philosophy statement, helping users reflect on their relationship with open source software and the Apache HTTP Server.

**Key Features:**
- Interactive questionnaire about open source usage
- Personalized manifesto generation
- Timestamped output files
- Reflection on software freedom principles
- Integration with Apache HTTP Server philosophy
- Educational component about open source values

**Process:**
1. Prompts for daily open source tool identification
2. Asks for personal definition of software freedom
3. Requests commitment to open source contribution
4. Generates timestamped manifesto file with philosophical content
