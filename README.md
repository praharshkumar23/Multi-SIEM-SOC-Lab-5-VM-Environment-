# 🛡️ Multi-SIEM SOC Lab (5-VM Environment)

![SOC Lab](https://img.shields.io/badge/Status-Active-brightgreen)
![SIEM](https://img.shields.io/badge/SIEMs-4%20Platforms-blue)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-Mapped-orange)

---

## 🎯 Project Overview

A hands-on SOC learning lab for working with security logs, investigating simulated activity, comparing SIEM workflows, and connecting Splunk alerts to Jira Cloud.

The environment brings together Splunk, Microsoft Sentinel, Wazuh, and the ELK Stack. The supporting setup and attack notes document the intended configuration and the investigation exercises. This is a personal lab, not a production SOC deployment.

---

## 🔍 Why This Project?

### Problem
I wanted to move beyond reading about SIEM platforms and get practical experience with log collection, alert investigation, and incident tracking. I also wanted to understand why the same activity can appear differently across tools.

### What I wanted to work through
- How Windows endpoint events are collected and searched.
- How to investigate suspicious authentication and process activity.
- How to compare alerts and queries across SIEM platforms.
- How to use event context and timelines before deciding whether to escalate.
- How a Splunk alert can be passed into a Jira incident workflow.

### What this lab covers
The repository contains setup instructions, simulated attack scenarios, detection queries, investigation notes, and a Splunk-to-Jira integration walkthrough. Detection comparisons should be treated as lab observations, not universal product rankings.

---

## 🏗️ Lab Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                  Host Machine (VirtualBox)                    │
│                                                              │
│  ┌─────────┐  ┌──────────┐  ┌────────┐  ┌───────────┐      │
│  │ Splunk  │  │ Sentinel │  │ Wazuh  │  │   ELK     │      │
│  │ Ubuntu  │  │ Ubuntu   │  │ Ubuntu │  │  Ubuntu   │      │
│  │ 4GB RAM │  │ 4GB RAM  │  │ 4GB RAM│  │  4GB RAM  │      │
│  └────┬────┘  └─────┬────┘  └───┬────┘  └─────┬─────┘      │
│       │             │           │              │             │
│       └─────────────┴───────────┴──────────────┘            │
│                           │                                  │
│              ┌────────────▼───────────┐                      │
│              │     Windows 10 VM      │                      │
│              │    (Attack Target)     │                      │
│              │  Sysmon + UF Installed │                      │
│              └────────────────────────┘                      │
└──────────────────────────────────────────────────────────────┘
                           │
                    ┌──────▼──────┐
                    │ Jira Cloud  │
                    │  (Tickets)  │
                    └─────────────┘
```

---

## 📊 VM Specifications

| VM | OS | Purpose | Tool | RAM | Storage |
|----|----|---------|------|-----|---------|
| VM1 | Ubuntu 22.04 | Log aggregation + Ticketing | Splunk 9.x + Jira Integration | 4GB | 50GB |
| VM2 | Ubuntu 22.04 | Cloud SIEM | Microsoft Sentinel | 4GB | 50GB |
| VM3 | Ubuntu 22.04 | Open-source SIEM | Wazuh 4.x | 4GB | 50GB |
| VM4 | Ubuntu 22.04 | Log analytics | ELK Stack 8.x | 4GB | 50GB |
| VM5 | Windows 10 | Attack target | Sysmon 15 + UF | 4GB | 60GB |

**Total Resources:** 20GB RAM, 260GB Storage

---

## 🔗 Jira Cloud Integration (Splunk → Jira Automation)

### Overview
Splunk is integrated with **Jira Cloud** to automatically create incident tickets when security alerts are triggered — replicating real enterprise SOC workflows.

### How It Works
```
Splunk Alert Triggered
        ↓
Alert Action: Jira Cloud Issue
        ↓
Jira Ticket Auto-Created (SOC Incident Response Project)
        ↓
SOC Analyst Investigates via KAN Board
```

### Setup Steps
1. Install **Splunk Add-on for Jira Cloud** from Splunkbase
2. Configure API token in Jira Cloud account settings
3. Add Jira alert action in Splunk with project key + issue type
4. Set priority field exactly matching Jira priorities (case-sensitive!)

### Real Bug I Fixed 🐛
```
ERROR: Priority (low) is not present under the domain
```
**Root cause:** Splunk was sending `low` but Jira requires `Low` (capital L)  
**Fix:** Updated alert action priority field to match exact Jira priority name  
**Lesson:** Always verify exact field values in SIEM-to-ticketing integrations

### Tickets Created
| Ticket | Title | Status | Priority |
|--------|-------|--------|----------|
| KAN-4 | Connection Test - Splunk to Jira | Investigating | Low |
| KAN-5 | Connection Test - Splunk to Jira | Investigating | Low |
| KAN-6 | Connection Test - Splunk to Jira | Investigating | Low |

---

## 🧰 Prerequisites

### Hardware
- **Minimum:** 16GB RAM, 300GB free storage
- **Recommended:** 32GB RAM, 500GB SSD

### Software
- VirtualBox / VMware Workstation Pro
- Ubuntu 22.04 ISO
- Windows 10 ISO
- Microsoft Azure account (free tier)
- Splunk free trial / developer license
- Jira Cloud free account (atlassian.net)

### Knowledge
- Basic Linux command line
- Windows Event Logs fundamentals
- TCP/IP networking
- Log analysis concepts

---

## 🎯 What You'll Learn

### Technical Skills
- ✅ Deploy and configure 4 production SIEM platforms
- ✅ Forward logs from Windows to multiple SIEMs
- ✅ Write detection queries (SPL, KQL, Lucene)
- ✅ Simulate MITRE ATT&CK techniques
- ✅ Perform behavioral analysis
- ✅ Integrate SIEM with Jira for automated ticketing

### Investigation Skills
- ✅ Correlate events across multiple sources
- ✅ Reconstruct attack timelines
- ✅ Validate true vs false positives
- ✅ Extract IOCs from logs
- ✅ Map attacks to MITRE ATT&CK framework

### SOC Operations
- ✅ Alert triage across platforms
- ✅ Incident ticket management via Jira
- ✅ Incident documentation
- ✅ Cross-platform detection comparison

---

## 🧪 What I Worked On

I used the lab to work through the main parts of a SOC investigation:

- Set up SIEM components and prepared them to receive security events.
- Configured Windows event collection using the Splunk Universal Forwarder and Sysmon.
- Worked with Windows authentication, process, and system activity.
- Used SPL and KQL examples to search for suspicious activity.
- Reviewed simulated scenarios such as repeated failed logons, encoded PowerShell, persistence, log clearing, and unusual network activity.
- Used MITRE ATT&CK technique IDs to describe the behaviour being investigated.
- Connected Splunk alert actions to Jira Cloud so an alert could create an incident ticket.

The attack scenarios and queries are documented in [ATTACKS-AND-FINDINGS.md](./ATTACKS-AND-FINDINGS.md). The installation steps are in [SETUP.md](./SETUP.md).

---

## 🔎 How I Approach an Investigation

For each simulated alert, the aim is to establish what happened before deciding whether it needs escalation:

1. Confirm that the relevant endpoint logs reached the SIEM.
2. Check the event fields, timestamp, hostname, user, and source.
3. Search for related events around the same time.
4. Build a short timeline instead of judging one event in isolation.
5. Check whether the activity has a legitimate explanation.
6. Record the evidence and map the behaviour to MITRE ATT&CK where appropriate.
7. Document the verdict and any follow-up action.

An alert is a starting point for investigation, not proof of compromise. The queries in this repository are examples to test and tune in the lab.

---

## 🛠️ Issues I Ran Into

One issue came up while connecting Splunk alert actions to Jira Cloud. Jira rejected the priority value because the integration sent `low`, while the Jira project expected `Low`.

I checked the configured priority values and changed the alert action to use the exact value expected by Jira. The integration then created test tickets. The README's Jira section includes the error and the correction.

This was a useful reminder to check field mappings and accepted values when troubleshooting integrations.

---

## 📚 What I Learned

Working through this lab gave me practice with Windows log collection, SIEM searches, event correlation, basic alert triage, MITRE ATT&CK mapping, and incident documentation. It also showed me why context matters: a process or authentication event on its own may not be enough to decide whether activity is malicious.

---

## ⚠️ Scope and Limitations

This is a learning environment using simulated activity. Results depend on the data sources, rules, configurations, and test conditions used at the time. A detection gap in one test does not prove that a SIEM product cannot detect that behaviour.

The numerical detection and false-positive comparisons elsewhere in the repository should not be treated as independently validated performance measurements unless the test dataset, rule versions, time window, and calculation method are documented. The lab also does not represent a production deployment.

---

## 📂 Repository Structure

```
Multi-SIEM-SOC-Lab/
├── README.md
├── SETUP.md
├── ATTACKS-AND-FINDINGS.md

---

## 📊 Key Results

### Detection Comparison (Top 5 Attacks)

| Attack Type | Splunk | Sentinel | Wazuh | ELK | Best SIEM |
|-------------|--------|----------|-------|-----|-----------|
| RDP Brute Force | ✅ Real-time | ✅ Real-time | ✅ Real-time | ⚠️ 1min delay | Splunk/Sentinel |
| PowerShell Obfuscation | ✅ Context-aware | ✅✅ Best context | ⚠️ Generic alert | ⚠️ Needs tuning | **Sentinel** |
| 0/70 VT Malware | ✅ Behavioral | ✅✅ Best correlation | ⚠️ Partial | ❌ Missed | **Sentinel** |
| Lateral Movement | ✅ Detected | ✅✅ Identity context | ✅ Detected | ⚠️ Manual work | **Sentinel** |
| Mimikatz (Memory) | ✅ Sysmon Event 10 | ✅ Sysmon Event 10 | ✅ Sysmon Event 10 | ✅ Sysmon Event 10 | Tied |

**🥇 Winner:** Microsoft Sentinel — best out-of-box behavioral correlation  
**🥈 Runner-up:** Splunk — best query flexibility + Jira automation  
**🏆 Best Open-Source:** Wazuh — real-time, easiest deployment  

---

## 🛠️ Tools Used

### SIEM Platforms
- Splunk Enterprise 9.x
- Microsoft Sentinel (Azure Log Analytics)
- Wazuh 4.x
- ELK Stack 8.x (Elasticsearch, Logstash, Kibana)

### Ticketing & Automation
- Jira Cloud (Atlassian)
- Splunk Add-on for Jira Cloud
- Automated alert-to-ticket pipeline

### Attack Tools
- Kali Linux (Hydra, Nmap, Metasploit)
- Atomic Red Team
- Mimikatz
- Empire C2 Framework

### Detection Enhancement
- Sysmon 15.0 (Enhanced Windows logging)
- Splunk Universal Forwarder
- VirusTotal API
- AbuseIPDB API
- MITRE ATT&CK Navigator

---

## 🚀 Quick Start

### Step 1: Setup Environment
Follow **[SETUP.md](./SETUP.md)** to:
1. Create 5 VMs
2. Install all 4 SIEM platforms
3. Configure log forwarding
4. Install Sysmon on Windows VM
5. Setup Jira Cloud integration

**Estimated time:** 8-10 hours

### Step 2: Run Attack Scenarios
Follow **[ATTACKS-AND-FINDINGS.md](./ATTACKS-AND-FINDINGS.md)** to:
1. Simulate 30+ attacks
2. Investigate in each SIEM
3. Compare detection capabilities
4. Document findings

**Estimated time:** 15-20 hours

---

## 🎓 For Your CV

> "Built a multi-SIEM SOC learning lab using Splunk, Microsoft Sentinel, Wazuh, and the ELK Stack. Worked on Windows log collection, simulated security-event investigations, detection queries, MITRE ATT&CK mapping, and Splunk-to-Jira alert ticketing."

---

## 📜 License
MIT License — Free to use for learning and portfolio purposes.


## Beginner-Friendly Terms & Lab Guide

| Term | Plain-English meaning |
|---|---|
| **SIEM** | Security Information and Event Management — a platform that collects, searches, and correlates security logs. |
| **Multi-SIEM** | Using more than one SIEM platform to compare how each one ingests data, detects activity, and presents alerts. |
| **Splunk** | A platform used to search and analyze machine-generated data with SPL. |
| **Microsoft Sentinel** | Microsoft's cloud-based SIEM and security orchestration platform; KQL is used to query its data. |
| **Wazuh** | An open-source security monitoring platform that includes log analysis, endpoint monitoring, and security detection capabilities. |
| **ELK Stack** | Elasticsearch, Logstash, and Kibana — tools commonly used to collect, search, and visualize log data. |
| **Sysmon** | A Windows system service that records detailed activity such as process creation and network connections. |
| **Universal Forwarder (UF)** | A lightweight Splunk agent that forwards data from a machine to a Splunk instance. |
| **Virtual machine (VM)** | A software-based computer that runs its own operating system inside a host computer. |
| **Log ingestion** | The process of collecting data and bringing it into a SIEM for searching. |
| **Correlation** | Connecting multiple events to identify a larger activity pattern. |
| **Signature-based detection** | Detection that looks for a known pattern or indicator. |
| **Behaviour-based detection** | Detection that looks for unusual activity or sequences of behaviour. |
| **Detection gap** | An attack or activity that one tool does not identify under the tested configuration. |
| **Jira ticket automation** | Automatically creating a work item when an alert meets defined conditions. A ticket records the investigation; it does not itself contain the threat. |
| **MITRE ATT&CK** | A framework that names and organizes attacker tactics and techniques. |

### How to interpret the lab results

A comparison is only meaningful when the SIEM platforms receive comparable data, use clearly documented rules, and share the same test window. A platform not generating an alert does not automatically mean it cannot detect the activity; parsing, configuration, licensing, and rule coverage may differ. Record the exact setup and validate each finding.

**Resource note:** A five-VM setup can be resource-intensive. Start with one SIEM and one endpoint, confirm log flow, and add platforms gradually.


---

## Maintainer & Learning Notes

Maintained by **Praharsh Kumar** as part of an entry-level cybersecurity and technical learning portfolio. This README is written to help beginners understand the purpose of the project and the terms used in it.

When reusing any dataset, screenshot, sample log, code, or other third-party material, keep the original author's credit and follow the source project's license. Existing source references in this README are retained.

[GitHub](https://github.com/praharshkumar23) · [LinkedIn](https://www.linkedin.com/in/praharshkumar23)
