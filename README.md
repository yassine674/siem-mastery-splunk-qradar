<div align="center">

# 📊 SIEM Mastery — Splunk & QRadar

### Comprehensive Training on Two Enterprise-Grade SIEM Platforms

[![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)](https://github.com/yassine674/siem-mastery-splunk-qradar)
[![Splunk](https://img.shields.io/badge/Splunk-Enterprise_9.1-000000?style=for-the-badge&logo=splunk&logoColor=white)](https://www.splunk.com/)
[![QRadar](https://img.shields.io/badge/IBM-QRadar_7.5-054ADA?style=for-the-badge&logo=ibm&logoColor=white)](https://www.ibm.com/qradar)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

*Hands-on detection engineering across multiple SIEM platforms*

[📖 Documentation](#documentation) • [🚀 Labs](#labs) • [🎯 Use Cases](#use-cases) • [📈 Dashboards](#dashboards)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Learning Path](#learning-path)
- [Lab Architecture](#lab-architecture)
- [Splunk Training](#splunk-training)
- [QRadar Training](#qradar-training)
- [Detection Use Cases](#detection-use-cases)
- [Custom Dashboards](#custom-dashboards)
- [Advanced Topics](#advanced-topics)
- [Comparison Matrix](#comparison-matrix)
- [Screenshots](#screenshots)
- [Learning Outcomes](#learning-outcomes)
- [Resources](#resources)
- [Author](#author)

---

## 🎯 Overview

This comprehensive training program covers **two major enterprise SIEM platforms** — Splunk Enterprise and IBM QRadar. Through hands-on labs, you'll master log ingestion, correlation rule creation, dashboard development, and incident investigation techniques applicable across different SIEM technologies.

### Project Objectives

- ✅ Deploy and configure Splunk Enterprise and IBM QRadar
- ✅ Onboard multi-source logs (firewalls, AD, servers, endpoints)
- ✅ Create custom correlation rules and detection use cases
- ✅ Build executive and operational security dashboards
- ✅ Perform advanced threat hunting with SPL and AQL queries
- ✅ Compare SIEM architectures and capabilities

---

## 📚 Learning Path
```
Phase 1: Foundations
├── SIEM Concepts & Architecture
├── Log Sources & Data Models
└── Query Language Basics

Phase 2: Splunk Deep Dive (Weeks 1-3)
├── Installation & Initial Configuration
├── Universal Forwarder Deployment
├── SPL Query Mastery
├── Correlation Searches & Alerts
├── Dashboard Development
└── ES (Enterprise Security) Add-on

Phase 3: QRadar Deep Dive (Weeks 4-6)
├── Installation & Configuration
├── Log Source Management
├── AQL (Ariel Query Language)
├── Custom Rules & Building Blocks
├── Offense Management
└── Report Generation

Phase 4: Advanced Detection Engineering (Weeks 7-8)
├── Cross-SIEM Detection Strategies
├── MITRE ATT&CK Mapping
├── Threat Hunting Workflows
└── Performance Optimization
```

---

## 🏗️ Lab Architecture

### Splunk Environment
```
┌────────────────────────────────────────────────────────┐
│              Splunk Enterprise (All-in-One)            │
│                   Ubuntu 22.04 / 16GB RAM              │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │   Indexer    │  │ Search Head  │  │ Deployment  │ │
│  │              │◄─┤              │◄─┤   Server    │ │
│  └──────────────┘  └──────────────┘  └─────────────┘ │
└────────────────────────────────────────────────────────┘
                         ▲
                         │ Port 9997 (forwarding)
                         │
      ┌──────────────────┼──────────────────┐
      │                  │                  │
┌─────▼──────┐  ┌────────▼────────┐  ┌─────▼──────┐
│ Palo Alto  │  │  Windows DC     │  │   Linux    │
│  Firewall  │  │  (AD Logs)      │  │  Servers   │
│   (Syslog) │  │  (WinEvent)     │  │  (Syslog)  │
└────────────┘  └─────────────────┘  └────────────┘
```

### QRadar Environment
```
┌────────────────────────────────────────────────────────┐
│                 IBM QRadar Console                      │
│                 RHEL 8.8 / 32GB RAM                     │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │   Event      │  │    Flow      │  │   Ariel DB  │  │
│  │  Processor   │  │  Processor   │  │             │  │
│  └──────────────┘  └──────────────┘  └─────────────┘  │
└────────────────────────────────────────────────────────┘
                         ▲
                         │ Syslog (514), WinCollect
                         │
      ┌──────────────────┼──────────────────┐
      │                  │                  │
┌─────▼──────┐  ┌────────▼────────┐  ┌─────▼──────┐
│ Cisco ASA  │  │  Windows DC     │  │  Network   │
│  Firewall  │  │  (WinCollect)   │  │   Flows    │
└────────────┘  └─────────────────┘  └────────────┘
```

---

## 🔵 Splunk Training

### Module 1: Installation & Setup

**Step 1: Install Splunk Enterprise**
```bash
# Download Splunk
wget -O splunk-9.1.3-linux-2.6-amd64.deb 'https://download.splunk.com/products/splunk/releases/9.1.3/linux/splunk-9.1.3-linux-2.6-amd64.deb'

# Install
sudo dpkg -i splunk-9.1.3-linux-2.6-amd64.deb

# Start Splunk
sudo /opt/splunk/bin/splunk start --accept-license --answer-yes

# Enable boot start
sudo /opt/splunk/bin/splunk enable boot-start
```

**Step 2: Initial Configuration**
```bash
# Create admin user
sudo /opt/splunk/bin/splunk edit user admin -password 'NewSecureP@ss!' -role admin -auth admin:changeme

# Enable receiving on port 9997
sudo /opt/splunk/bin/splunk enable listen 9997 -auth admin:NewSecureP@ss!
```

---

### Module 2: Universal Forwarder Deployment

**Windows Forwarder Installation:**
```powershell
# Download UF
Invoke-WebRequest -Uri "https://download.splunk.com/products/universalforwarder/releases/9.1.3/windows/splunkforwarder-9.1.3-x64-release.msi" -OutFile "splunkuf.msi"

# Silent install
msiexec /i splunkuf.msi RECEIVING_INDEXER="192.168.1.100:9997" AGREETOLICENSE=Yes SERVICESTARTTYPE=auto LAUNCHSPLUNK=1 /quiet

# Configure inputs.conf
$InputsConf = @"
[WinEventLog://Security]
disabled = 0
index = windows

[WinEventLog://System]
disabled = 0
index = windows

[WinEventLog://Application]
disabled = 0
index = windows
"@

Set-Content -Path "C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf" -Value $InputsConf
```

**Linux Forwarder Installation:**
```bash
# Download and install
wget -O splunkforwarder.tgz 'https://download.splunk.com/products/universalforwarder/releases/9.1.3/linux/splunkforwarder-9.1.3-Linux-x86_64.tgz'
sudo tar xvzf splunkforwarder.tgz -C /opt

# Configure forward server
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.1.100:9997 -auth admin:changeme

# Monitor syslog
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/syslog -index linux

# Start forwarder
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```

---

### Module 3: SPL Query Mastery

**Basic Searches:**
```spl
# Search all Windows security events
index=windows sourcetype=WinEventLog:Security

# Filter by Event ID
index=windows EventCode=4624
| stats count by Account_Name

# Time-based search
index=windows earliest=-24h latest=now
| timechart span=1h count by EventCode
```

**Advanced SPL:**
```spl
# Detect brute force attacks
index=windows EventCode=4625
| stats count by src_ip, Account_Name
| where count > 5
| eval severity=case(count>10, "Critical", count>5, "High", 1=1, "Medium")
| table src_ip, Account_Name, count, severity

# Lateral movement detection
index=windows EventCode=4624 Logon_Type=3
| stats dc(dest) as unique_destinations by src_ip
| where unique_destinations > 5
| sort - unique_destinations
```

**Subsearches:**
```spl
# Find accounts with failed logins that later succeeded
index=windows EventCode=4624
[search index=windows EventCode=4625 
| stats count by Account_Name 
| where count > 3 
| fields Account_Name]
| table _time, Account_Name, src_ip
```

---

### Module 4: Correlation Searches & Alerts

**Create Saved Search:**
```spl
# Name: Multiple Failed Logins Detection
# Description: Alerts on 5+ failed logins within 10 minutes

index=windows EventCode=4625
| bucket _time span=10m
| stats count by _time, Account_Name, src_ip
| where count >= 5
| eval alert_message="Possible brute force: ".Account_Name." from ".src_ip
```

**Alert Configuration:**
- **Cron Schedule**: `*/10 * * * *` (every 10 minutes)
- **Trigger Condition**: Number of results > 0
- **Actions**: 
  - Send email to `soc@company.com`
  - Run script: `/opt/splunk/bin/scripts/block_ip.sh`
  - Create incident in ServiceNow

---

### Module 5: Dashboard Development

**Executive Security Dashboard (XML):**
```xml
<dashboard>
  <label>Security Operations Overview</label>
  <row>
    <panel>
      <title>Total Events (24h)</title>
      <single>
        <search>
          <query>index=* earliest=-24h | stats count</query>
        </search>
      </single>
    </panel>
    <panel>
      <title>Critical Alerts</title>
      <single>
        <search>
          <query>index=windows severity=critical earliest=-24h | stats count</query>
        </search>
        <option name="drilldown">none</option>
        <option name="rangeColors">["0x65A637","0xF7BC38","0xF58F39","0xD93F3C"]</option>
      </single>
    </panel>
  </row>
  
  <row>
    <panel>
      <title>Failed Logins by Hour</title>
      <chart>
        <search>
          <query>
            index=windows EventCode=4625 earliest=-24h
            | timechart span=1h count
          </query>
        </search>
        <option name="charting.chart">line</option>
        <option name="charting.axisY.scale">linear</option>
      </chart>
    </panel>
  </row>
  
  <row>
    <panel>
      <title>Top Offending IPs</title>
      <table>
        <search>
          <query>
            index=windows EventCode=4625 earliest=-24h
            | stats count by src_ip
            | sort - count
            | head 10
          </query>
        </search>
      </table>
    </panel>
  </row>
</dashboard>
```

---

## 🔴 QRadar Training

### Module 1: Installation & Setup

**Prerequisites:**
- RHEL 8.8 or CentOS 8
- 32 GB RAM, 8 vCPUs
- 500 GB storage

**Installation Steps:**
```bash
# Mount ISO
sudo mount -o loop QRadar_7.5.0.iso /mnt

# Run installer
cd /mnt
sudo ./setup

# Follow interactive prompts:
# - Select "All-in-One" deployment
# - Configure network (static IP)
# - Set admin password
# - License activation
```

**Post-Installation:**
```bash
# Access web console
https://<QRADAR_IP>

# Default credentials: admin / initial setup password

# Update system
Admin > System and License Management > Updates
```

---

### Module 2: Log Source Configuration

**Add Syslog Source:**
```
Log Sources > Add > Syslog

Name: Cisco_ASA_Firewall
Log Source Type: Cisco ASA
Protocol: Syslog
Log Source Identifier: <FIREWALL_IP>
```

**Configure WinCollect Agent (Windows):**
```powershell
# Install WinCollect
msiexec /i wincollect-10.1.8.msi /quiet

# Configure in QRadar Console:
Admin > WinCollect > New Agent
Agent Name: DC01
Agent IP: 192.168.1.10

# Add Event Log:
Event Logs to Monitor:
- Security
- System
- Application
```

**Verify Log Collection:**
```
Log Activity > Search
[Manual Filter] Log Source = Cisco_ASA_Firewall
Time Range = Last 15 Minutes
```

---

### Module 3: AQL (Ariel Query Language)

**Basic Queries:**
```sql
-- All events from last hour
SELECT * FROM events WHERE LOGSOURCEID=5 LAST 1 HOURS

-- Count events by category
SELECT CATEGORYNAME(category), COUNT(*) 
FROM events 
GROUP BY category 
LAST 24 HOURS

-- Failed login attempts
SELECT sourceip, username, COUNT(*) as attempts
FROM events
WHERE CATEGORYNAME(category) ILIKE '%Authentication%'
  AND CATEGORYNAME(category) ILIKE '%Failure%'
GROUP BY sourceip, username
HAVING COUNT(*) > 5
LAST 1 HOURS
```

**Advanced AQL:**
```sql
-- Detect lateral movement (SMB connections to multiple hosts)
SELECT sourceip, 
       UNIQUECOUNT(destinationip) as unique_targets,
       COLLECT(destinationip) as targets
FROM flows
WHERE destinationport=445
GROUP BY sourceip
HAVING UNIQUECOUNT(destinationip) > 10
LAST 24 HOURS
ORDER BY unique_targets DESC

-- Find PowerShell command execution
SELECT "UTF8(payload)" as command,
       sourceip,
       username
FROM events
WHERE "UTF8(payload)" ILIKE '%powershell%'
  AND "UTF8(payload)" ILIKE '%Invoke-Expression%'
LAST 24 HOURS
```

---

### Module 4: Custom Rules

**Building Blocks:**
```
Offenses > Rules > New Building Block

Name: BB_Failed_SSH_Login
Test: Event matches "Failed password" in payload
Response: None (used in rules)
```

**Custom Rule:**
```
Offenses > Rules > New Rule (Event)

Name: RULE_SSH_Brute_Force
Test: 
  - Event matches BB_Failed_SSH_Login
  - when the event count is at least 5 in 10 minutes
  - when the Source IP is the same
Response:
  - Create offense
  - Severity: 7 (High)
  - Credibility: 5 (Medium)
```

**MITRE ATT&CK Mapping:**
```
Rule Properties:
- MITRE Tactic: Initial Access
- MITRE Technique: T1078 (Valid Accounts)
- MITRE Sub-Technique: T1078.003 (Local Accounts)
```

---

### Module 5: Offense Management

**Offense Workflow:**
```
1. Offense Triggered
   └─> Auto-assign to analyst based on severity

2. Initial Triage
   ├─> Review events contributing to offense
   ├─> Check source/destination reputation
   └─> Correlate with other offenses

3. Investigation
   ├─> Timeline analysis
   ├─> Query raw logs (AQL)
   └─> Pivot to network flows

4. Resolution
   ├─> Annotate offense with findings
   ├─> Close offense (True/False Positive)
   └─> Create ticket in ITSM
```

**Example Investigation:**
```sql
-- Get all events for specific offense
SELECT * FROM events 
WHERE INOFFENSE(12345)  -- Offense ID
ORDER BY starttime ASC

-- Check if IP appeared in other offenses
SELECT offenseid, description
FROM offenses
WHERE sourceip='192.168.1.50'
LAST 30 DAYS
```

---

## 🎯 Detection Use Cases

### Use Case 1: Kerberoasting Detection

**Splunk SPL:**
```spl
index=windows EventCode=4769 
    Ticket_Encryption_Type=0x17 
    Service_Name!="*$"
| stats count by Account_Name, Service_Name, src_ip
| where count > 3
| eval severity="High"
| table _time, Account_Name, Service_Name, src_ip, count, severity
```

**QRadar AQL:**
```sql
SELECT username, 
       CATEGORYNAME(highLevelCategory) as event_category,
       COUNT(*) as ticket_requests
FROM events
WHERE LOGSOURCETYPENAME(logsourceid) = 'Microsoft Windows Security Event Log'
  AND eventid = 4769
  AND "Ticket Encryption Type" = '0x17'
GROUP BY username
HAVING COUNT(*) > 3
LAST 1 HOURS
```

---

### Use Case 2: Data Exfiltration via DNS

**Splunk SPL:**
```spl
index=firewall sourcetype=pan:traffic app=dns
| stats sum(bytes_out) as total_bytes by src_ip, dest_ip
| where total_bytes > 1000000
| eval total_mb=round(total_bytes/1024/1024,2)
| table src_ip, dest_ip, total_mb
| sort - total_mb
```

**QRadar AQL:**
```sql
SELECT sourceip,
       destinationip,
       SUM(sourcebytes) as total_bytes
FROM flows
WHERE destinationport=53
GROUP BY sourceip, destinationip
HAVING SUM(sourcebytes) > 1000000
LAST 24 HOURS
ORDER BY total_bytes DESC
```

---

### Use Case 3: Privilege Escalation Detection

**Splunk SPL:**
```spl
index=windows EventCode=4672
    Privileges="*SeDebugPrivilege*"
| where Account_Name!="SYSTEM" AND Account_Name!="LOCAL SERVICE"
| stats count by Account_Name, Computer_Name, Logon_ID
| eval alert="Sensitive privilege assigned"
```

**QRadar AQL:**
```sql
SELECT username,
       hostname,
       "UTF8(payload)" as privileges
FROM events
WHERE eventid=4672
  AND "UTF8(payload)" ILIKE '%SeDebugPrivilege%'
  AND username NOT IN ('SYSTEM', 'LOCAL SERVICE')
LAST 24 HOURS
```

---

## 📊 Custom Dashboards

### Splunk Dashboard: Threat Hunting

**Key Metrics:**
- Failed authentication attempts (last 24h)
- Unique IPs with failed logins
- Top 10 targeted accounts
- Geographic distribution of attacks
- Timeline of suspicious activities

**SPL Queries:**
```spl
# Panel 1: Failed login trend
index=windows EventCode=4625
| timechart span=1h count

# Panel 2: Top targeted accounts
index=windows EventCode=4625
| stats count by Account_Name
| sort - count | head 10

# Panel 3: Geographic map
index=windows EventCode=4625
| iplocation src_ip
| geostats latfield=lat longfield=lon count
```

---

### QRadar Dashboard: Executive Summary

**Components:**
- Total offense count (open vs closed)
- MTTR (Mean Time to Respond)
- Top offense categories
- Compliance posture (PCI-DSS, HIPAA)
- Asset coverage percentage

**AQL for Metrics:**
```sql
-- Open offenses by severity
SELECT magnitude, COUNT(*) as count
FROM offenses
WHERE status='OPEN'
GROUP BY magnitude

-- Average time to close offenses (in hours)
SELECT AVG((closetime - starttime)/3600000) as avg_hours
FROM offenses
WHERE status='CLOSED'
LAST 30 DAYS
```

---

## 📈 Comparison Matrix

| Feature | Splunk Enterprise | IBM QRadar |
|---------|------------------|------------|
| **Query Language** | SPL (Search Processing Language) | AQL (Ariel Query Language) |
| **Data Model** | Schema-on-read | Schema-on-write |
| **Licensing** | Data volume (GB/day) | Events per second (EPS) |
| **Deployment** | Distributed (indexers, search heads) | All-in-one or distributed |
| **Machine Learning** | MLTK (add-on) | QRadar Advisor with Watson |
| **SOAR Integration** | Splunk Phantom | QRadar SOAR |
| **Asset Management** | ES Asset Database | Asset Model |
| **Compliance** | PCI, HIPAA, SOX dashboards | Built-in compliance reports |
| **Learning Curve** | Moderate (SPL intuitive) | Steep (complex UI) |
| **Community** | Large (Splunkbase apps) | Smaller (IBM ecosystem) |

**When to Choose:**
- **Splunk**: Flexible data analysis, diverse data sources, strong visualization
- **QRadar**: Deep packet inspection, compliance focus, IBM ecosystem

---

## 📸 Screenshots

### Splunk Enterprise Security Dashboard
<p align="center">
  <img src="assets/splunk-es-dashboard.png" width="800" alt="Splunk ES">
</p>

### QRadar Offense Management
<p align="center">
  <img src="assets/qradar-offenses.png" width="800" alt="QRadar Offenses">
</p>

### Custom Correlation Rule
<p align="center">
  <img src="assets/correlation-rule.png" width="800" alt="Correlation Rule">
</p>

---

## 🎓 Learning Outcomes

By completing this training, you will:

✅ **Master two enterprise SIEM platforms** (Splunk & QRadar)  
✅ **Write complex queries** in SPL and AQL  
✅ **Design detection use cases** mapped to MITRE ATT&CK  
✅ **Build actionable dashboards** for stakeholders  
✅ **Optimize SIEM performance** (data models, acceleration)  
✅ **Understand licensing models** and architecture trade-offs  
✅ **Transition skills** between different SIEM technologies  

---

## 📚 Resources

### Official Documentation
- [Splunk Documentation](https://docs.splunk.com/)
- [IBM QRadar Documentation](https://www.ibm.com/docs/en/qradar-common)
- [Splunk Enterprise Security](https://docs.splunk.com/Documentation/ES)

### Training & Certifications
- [Splunk Fundamentals (Free)](https://www.splunk.com/en_us/training/free-courses/splunk-fundamentals-1.html)
- [IBM QRadar SIEM Foundations](https://www.ibm.com/training/course/QRadar)
- [SANS SEC555: SIEM with Tactical Analytics](https://www.sans.org/cyber-security-courses/siem-with-tactical-analytics/)

### Community Resources
- [Splunk Answers Community](https://community.splunk.com/)
- [r/Splunk Reddit](https://reddit.com/r/Splunk)
- [IBM QRadar Community](https://community.ibm.com/community/user/security/communities/community-home?CommunityKey=f5b6e7f0-290d-4bc1-aa1a-d3e08bb2d2d8)


---

<div align="center">

**⭐ Found this helpful? Star the repository!**

</div>
