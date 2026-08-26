# 🏢 SOC Lab — Wazuh SIEM Implementation

![Wazuh Dashboard](https://img.shields.io/badge/Wazuh-v4.14.7-blue)
![Sysmon](https://img.shields.io/badge/Sysmon-v15.21-green)
![Ubuntu](https://img.shields.io/badge/Ubuntu-LTS-orange)
![Windows](https://img.shields.io/badge/Windows-10-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

> A fully functional Security Operations Center (SOC) lab built using Wazuh SIEM, Sysmon, and Windows 10. This project demonstrates real-time security monitoring, threat detection, vulnerability assessment, and compliance reporting.

---

## 🎯 Project Overview

This project involves building a **Security Operations Center (SOC) lab** from scratch using open-source tools. The lab simulates a real-world enterprise security environment where security analysts can monitor endpoints, detect threats, and respond to security incidents.

### 🌟 Why This Project?

- Hands-on experience with SIEM deployment and configuration
- Understanding of endpoint monitoring and logging
- Practical knowledge of threat detection and vulnerability assessment
- Foundation for incident response and threat hunting
- Skills development for cybersecurity careers

---

## 🏗️ Architecture

Windows 10 (Endpoint) 
    ↓
Sysmon (Advanced Logger)
    ↓
Wazuh Agent (v4.14.7)
    ↓
Ubuntu Server (Wazuh Manager)
    ↓
Wazuh Dashboard (Visualization)
    ↓
🟢 Fully Operational SOC Lab

---

## 🛠️ Technologies Used:

- SIEM Platform    -  Wazuh	v4.14.7
- OS (Server)	     -  Ubuntu	
- OS (Endpoint)	   -  Windows 10 Home	
- Advanced Logging -	Sysmon	v15.21
- Visualization	   -  Wazuh Dashboard	Built-in

---

## 🎯 Capabilities:

Feature	Status
- Log Aggregation	✅ Active
- Threat Detection	✅ Active
- Vulnerability Scanning	✅ Active
- CIS Benchmarking	✅ Active
- MITRE ATT&CK Mapping	✅ Active
- File Integrity Monitoring	✅ Active
- Compliance Reporting	✅ Active
- Real-time Alerts	✅ Active

---

## 📊 Sample Findings:


- 🔴 Critical Vulnerabilities:  11
- 🟠 High Vulnerabilities:     168
- 🟡 Medium Vulnerabilities:    48
- 🟢 Low Vulnerabilities:       1

CIS Benchmark Score: 27%
