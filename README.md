# 🛡️ Building a Mini SOC: Real-Time Threat Detection & Incident Response Lab with Wazuh XDR






## 📌 Project Overview

This project focuses on building a Mini Security Operations Center (SOC) environment using **Wazuh XDR** for real-time threat detection, endpoint monitoring, security event analysis, and incident response.

The lab environment consists of an Ubuntu Server running Wazuh components and a Windows 11 endpoint monitored through the Wazuh Agent.

The objective is to understand and perform practical SOC Level 1 (L1) activities, including monitoring security events, identifying suspicious activities, investigating alerts, creating custom detection rules, and exploring automated responses.

## 🎯 Project Objectives

- Build a Mini SOC environment using Wazuh XDR.
- Install and configure Wazuh Manager, Indexer, and Dashboard.
- Deploy Wazuh Agent on a Windows 11 endpoint.
- Monitor endpoint security events.
- Configure File Integrity Monitoring (FIM).
- Generate and investigate security alerts.
- Analyze failed login attempts.
- Perform controlled security event testing.
- Develop custom Wazuh detection rules.
- Explore MITRE ATT&CK technique mappings.
- Configure Wazuh Active Response.

## 🛠️ Tools & Technologies

| Technology              | Purpose                                  |
| ----------------------- | ---------------------------------------- |
| Wazuh 4.9               | Security monitoring and threat detection |
| Ubuntu Server 22.04 LTS | SOC server                               |
| Windows 11              | Monitored endpoint                       |
| Oracle VirtualBox       | Virtualization                           |
| Wazuh Manager           | Security event analysis                  |
| Wazuh Indexer           | Security data storage and indexing       |
| Wazuh Dashboard         | Security monitoring interface            |
| Wazuh Agent             | Endpoint event collection                |
| PowerShell              | Windows security testing                 |
| MITRE ATT&CK            | Threat technique classification          |

## 🏗️ Lab Architecture

This section presents the overall architecture of the Mini Security Operations Center (SOC) environment built using Wazuh XDR.

The architecture consists of a Windows 11 host configured with the Wazuh Agent and an Ubuntu Server 22.04 virtual machine hosting the Wazuh Manager, Wazuh Indexer, and Wazuh Dashboard.

The Wazuh Agent collects endpoint security events and forwards them to the Wazuh Manager for analysis and threat detection. The Wazuh Indexer stores and indexes security data, while the Wazuh Dashboard provides a centralized interface for monitoring alerts, investigating security events, and analyzing potential threats.

The lab also incorporates custom detection rules, File Integrity Monitoring (FIM), Rootcheck, Security Configuration Assessment (SCA), and Active Response capabilities.

A SOC Level 1 analyst accesses the Wazuh Dashboard through a web browser to monitor security alerts, investigate suspicious activities, and perform incident analysis.

### Architecture Diagram

![Wazuh SOC Lab Architecture](screenshots/07_final_report/50_Wazuh_SOC_Architecture.drawio.png)

## 📅 Project Implementation

### Day 1: Environment Setup

- Installed Oracle VirtualBox.
- Downloaded Ubuntu Server 22.04 LTS.
- Created a Wazuh virtual machine.
- Configured RAM, CPU, storage, and network settings.
- Installed Ubuntu Server.
- Enabled OpenSSH server.
- Verified network connectivity.

### Day 2: Wazuh Server Installation

- Updated Ubuntu Server packages.
- Downloaded the Wazuh installation script.
- Performed an all-in-one Wazuh installation.
- Installed Wazuh Manager.
- Installed Wazuh Indexer.
- Installed Wazuh Dashboard.
- Retrieved administrator credentials.
- Verified Wazuh services.

### Day 3: Windows 11 Agent Deployment

- Downloaded the Wazuh Windows Agent.
- Installed the agent on Windows 11.
- Connected the endpoint to Wazuh Manager.
- Verified agent connectivity.
- Configured File Integrity Monitoring.
- Enabled Rootcheck.
- Enabled Security Configuration Assessment (SCA).

### Day 4: Security Event Generation & Analysis

Performed controlled security testing in the lab environment.

**Activities:**

- Simulated failed Windows login attempts.
- Used the harmless EICAR antivirus test file.
- Enabled Windows audit policies.
- Tested access to a protected Windows registry location.
- Investigated security events in Wazuh Dashboard.
- Reviewed File Integrity Monitoring events.
- Examined file hashes (MD5, SHA1, SHA256).
- Explored vulnerability detection inventory.
- Reviewed MITRE ATT&CK technique mappings.

### Day 5: Custom Detection Rules & Incident Response

**USB Device Detection**

Created a custom Wazuh rule to detect Windows USB device connection events.

- Rule ID: `100001`
- Event ID: `6416`
- MITRE ATT&CK: `T1091`

**Suspicious PowerShell Detection**

Created a custom rule to identify potentially suspicious PowerShell commands.

- Rule ID: `100002`
- Detection level: `10`
- MITRE ATT&CK: `T1059.001`

**Active Response**

Explored Wazuh Active Response configuration using the firewall-drop command for automated response to matching security events.

## 🔍 Security Monitoring Use Cases

| Use Case                  | Description                                         |
| ------------------------- | --------------------------------------------------- |
| Failed Login Detection    | Identify repeated failed authentication attempts    |
| File Integrity Monitoring | Detect file creation and modification               |
| EICAR Test Detection      | Test antivirus detection event collection           |
| USB Device Detection      | Monitor USB device connection events                |
| PowerShell Monitoring     | Identify potentially suspicious PowerShell commands |
| Vulnerability Detection   | Review installed software for known vulnerabilities |
| MITRE ATT&CK              | Map security events to attack techniques            |
| Active Response           | Explore automated response configurations           |

## 📂 Repository Structure

```text
Mini-SOC-Wazuh-Threat-Detection/
│
├── README.md
│
├── screenshots/
│   │
│   ├── 01_server_setup/
│   ├── 02_agent_deployment/
│   ├── 03_monitoring_configuration/
│   ├── 04_security_event_testing/
│   ├── 05_alert_investigation/
│   ├── 06_custom_rules_response/
│   └── 07_final_report/
```

## 📸 Screenshots & Project Evidence

Project screenshots are organized into seven implementation stages:

| Folder                        | Description                         |
| ----------------------------- | ----------------------------------- |
| `01_server_setup`             | VirtualBox and Ubuntu Server setup  |
| `02_agent_deployment`         | Windows Wazuh Agent deployment      |
| `03_monitoring_configuration` | Endpoint monitoring configuration   |
| `04_security_event_testing`   | Security event testing              |
| `05_alert_investigation`      | Wazuh alert investigation           |
| `06_custom_rules_response`    | Custom detection and response rules |
| `07_final_report`             | Final project report and evidence   |

## 📚 Key Learning Outcomes

- Understanding SOC Level 1 operations.
- Endpoint security monitoring.
- Wazuh XDR installation and configuration.
- Windows security event analysis.
- File Integrity Monitoring.
- Threat detection and alert investigation.
- Custom detection rule development.
- MITRE ATT&CK framework.
- Vulnerability monitoring.
- Incident response fundamentals.

## 🚀 Future Enhancements

- Integrate multiple Windows endpoints.
- Develop additional custom detection rules.
- Improve alert correlation.
- Explore threat intelligence integration.
- Implement additional automated incident response use cases.

## ⚠️ Disclaimer

This project is intended for educational and authorized cybersecurity lab testing only.

Security simulations must be performed in a controlled environment.

The EICAR test file is a harmless antivirus test artifact and is not actual malware.

Never expose administrator passwords, private keys, or sensitive credentials in this repository.

## 👨‍💻 Author

**Akshay**

Cybersecurity Enthusiast | Aspiring SOC Analyst

GitHub: [@akshay-j01](https://github.com/akshay-j01)

**Project:** Mini SOC – Real-Time Threat Detection & Incident Response Lab with Wazuh XDR

---

⭐ If you find this project useful, feel free to explore the repository!
