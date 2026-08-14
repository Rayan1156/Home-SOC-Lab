# Home SOC Lab

A hands-on cybersecurity lab focused on security monitoring, threat detection, log analysis, investigation, and incident response.

## 🎯 Objectives

* Build a virtualized Security Operations Center (SOC)
* Deploy and configure Wazuh
* Collect endpoint security telemetry
* Generate controlled security events
* Investigate alerts and identify indicators of compromise
* Develop and test detection scenarios
* Document investigations and incident-response procedures

## 🏗️ Planned Architecture

```text
                    Home SOC Lab
                         │
              ┌──────────┼──────────┐
              │          │          │
          Wazuh SOC   Windows    Kali Linux
           Server     Endpoint     Attacker
              │          │          │
              └──────────┴──────────┘
                         │
                    Security Events
                         │
                         ▼
                    Wazuh SIEM
                         │
                         ▼
                  Alert & Investigation
```

## 🔧 Technologies

* VirtualBox
* Ubuntu Server
* Wazuh
* Windows
* Sysmon
* Kali Linux
* Git & GitHub

## 🔍 Planned Detection Scenarios

* SSH brute-force attempts
* Windows authentication failures
* Network reconnaissance
* Suspicious PowerShell activity
* Suspicious process execution
* Persistence techniques
* Multi-stage attack investigation

## 📁 Repository Structure

```text
home-soc-lab/
├── architecture/
├── setup/
├── detections/
├── investigations/
├── screenshots/
└── lessons-learned.md
```

## 📌 Project Status

**Status:** 🟡 In Progress

### Completed

* [x] GitHub repository created
* [x] SOC server deployed
* [ ] Wazuh installed
* [ ] Windows endpoint deployed
* [ ] Endpoint telemetry configured
* [ ] First detection investigated
* [ ] First incident documented

## ⚠️ Disclaimer

All security testing in this project is performed inside an isolated lab environment on systems owned or controlled by the lab operator. The techniques are intended for defensive security learning and detection development.
