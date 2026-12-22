# Multi-SIEM SOC Lab — 5-VM Environment

A practical home lab for learning how to collect Windows security telemetry, investigate simulated activity across SIEM platforms, compare detection workflows, and connect alerts to incident tracking.

The lab material covers **Splunk, Microsoft Sentinel, Wazuh, and the Elastic Stack**, with a Windows endpoint as the main telemetry source. It is a personal learning environment, not a production SOC deployment.

## Lab at a glance

| Component | Role |
|---|---|
| Splunk Enterprise | Search, alerting and SPL-based investigation |
| Microsoft Sentinel | Cloud SIEM workspace and KQL-based investigation in Azure |
| Wazuh | Open-source security monitoring and alert review |
| Elastic Stack | Log search and analysis using Elasticsearch and Kibana |
| Windows 10 endpoint | Test endpoint with Windows Event Logs and Sysmon |
| Jira Cloud | Optional incident-ticket workflow connected to Splunk |

**Architecture note:** The setup guide describes five local VMs (four Ubuntu nodes and one Windows endpoint). Microsoft Sentinel itself is an Azure cloud service, not an Ubuntu VM; the guide separately labels one Ubuntu node `Sentinel-Agent`. Azure resources and Jira Cloud are external services and are not included in the local VM count.

## What is in this repository

| File | Purpose |
|---|---|
| [SETUP.md](SETUP.md) | Virtual network, VM preparation, SIEM setup, Windows telemetry and Jira integration |
| [ATTACKS-AND-FINDINGS.md](ATTACKS-AND-FINDINGS.md) | 15 documented lab scenarios, investigation notes, queries and observations |

## Investigation workflow

The lab is designed around an analyst workflow rather than simply generating alerts:

1. Confirm the expected log source is connected and events are arriving.
2. Review the event fields, timestamp, host, user and source context.
3. Search for related activity and build a timeline.
4. Compare the evidence across the available SIEM platforms.
5. Separate suspicious indicators from legitimate explanations.
6. Record the conclusion, confidence, limitations and recommended follow-up.
7. Where configured, use a Splunk alert action to create a Jira ticket for tracking.

An alert is a lead to investigate, not proof of compromise. Queries and results in the repository are examples from a particular lab configuration; they need validation before reuse.

## Scenarios covered

The investigation guide documents scenarios including:

- Repeated RDP and SSH authentication failures.
- Password spraying and suspicious successful logons.
- Encoded PowerShell and other execution activity.
- Credential-access and lateral-movement simulations.
- Scheduled-task and registry persistence.
- Reconnaissance, reverse-shell and network activity.
- Log tampering, ransomware simulation and suspected data exfiltration.

Each scenario should be treated as a controlled lab exercise. Review the guide's prerequisites and safety notes before running anything.

## What I worked through

The documented work includes preparing the VM environment, configuring Windows event collection with Sysmon and the Splunk Universal Forwarder, searching Windows security and process activity, writing SPL/KQL examples, comparing the resulting observations, and troubleshooting the Splunk-to-Jira priority mapping.

One concrete integration issue documented in the README history was a Jira priority value mismatch: the alert action sent `low`, while the Jira project expected `Low`. Correcting the exact field value allowed the test tickets to be created. This is a useful example of validating field mappings across integrations.

## Requirements

The setup is resource-intensive. The current guide allocates approximately 4 GB RAM per VM, so plan for **at least 20 GB of VM memory allocation plus host operating-system overhead**, and sufficient free disk space for multiple virtual disks and logs.

You will also need:

- VirtualBox or VMware.
- Ubuntu Server and Windows installation media.
- A Microsoft Azure account for Sentinel resources.
- Splunk and Jira Cloud access for the optional integration.
- Basic Linux, Windows Event Log and TCP/IP knowledge.

Start with one SIEM and one endpoint if your host cannot run the full environment comfortably. Add the remaining platforms in stages.

## Scope and limitations

- This is a learning lab using simulated activity and test data.
- Results depend on the event sources, parsing, enabled rules, product versions and configuration used during each test.
- The repository does not establish a universal ranking of SIEM products.
- A detection gap in one test does not prove that a platform cannot detect the behaviour under other configurations.
- The attack guide contains security-testing procedures. Use disposable VMs on an isolated host-only network, and never run simulations against systems or accounts without explicit authorisation.
- Do not expose lab services to the public internet or reuse real credentials, API keys or organisational data.

## Maintainer

Maintained by [Praharsh Kumar](https://github.com/praharshkumar23) as a hands-on SOC learning project. The goal is to document the setup, investigation process, troubleshooting and lessons learned — not just the tool installation steps.
