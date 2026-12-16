# SOC Threat Detection & Investigation

![Domain](https://img.shields.io/badge/Domain-Cybersecurity-0D1117?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-SOC%20%26%20Blue%20Team-0969DA?style=flat-square)
![Type](https://img.shields.io/badge/Type-Personal%20Project-6E7681?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-238636?style=flat-square)

## Overview

A multi-layer cybersecurity project focused on security control validation, threat detection, security monitoring, and incident investigation.

The project integrates network segmentation, firewall security, intrusion detection, endpoint telemetry, and SIEM analytics to demonstrate practical Security Operations Center (SOC) capabilities across controlled laboratory environments.

**[View Full Technical Report (PDF)](./SOC-Threat-Detection-and-Investigation.pdf)**

## Security Architecture

The project follows a defense-in-depth approach across five security layers.

| Security Layer | Technology | Function |
|---|---|---|
| Network Security | Cisco Packet Tracer | Segmentation and access control |
| Perimeter Security | Palo Alto Firewall | Policy enforcement and threat prevention |
| Network Visibility | Wireshark & Suricata | Traffic inspection and intrusion detection |
| Endpoint Visibility | Microsoft Sysmon | Process, network and file telemetry |
| Security Operations | Splunk SIEM | Detection, correlation and investigation |

## Technology Stack

![Cisco](https://img.shields.io/badge/Cisco-049FD9?style=flat-square&logo=cisco&logoColor=white)
![Palo Alto](https://img.shields.io/badge/Palo%20Alto%20Networks-F04E23?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-FF6B00?style=flat-square)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D4?style=flat-square)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![MITRE](https://img.shields.io/badge/MITRE%20ATT%26CK-C8102E?style=flat-square)

## Implementation

| Phase | Technical Implementation |
|---|---|
| 01 — Network Segmentation | VLANs, ACLs, inter-VLAN routing, switch hardening and syslog |
| 02 — Firewall Security | Security policies, traffic filtering, threat prevention and log analysis |
| 03 — Packet Analysis | TCP sessions, protocol inspection and connection behavior analysis |
| 04 — Intrusion Detection | Custom IDS signatures, PCAP inspection and alert validation |
| 05 — Endpoint Monitoring | Process execution, network connections and file creation monitoring |
| 06 — SIEM Operations | SPL queries, detection logic, field extraction and event correlation |

## Detection Use Cases

| Use Case | Detection Objective |
|---|---|
| Network Port Scanning | Identify network service discovery activity |
| SSH Brute Force | Detect repeated authentication failures |
| Suspicious PowerShell | Identify potentially suspicious command execution |
| Outbound Connections | Investigate unusual or repeated network communication |
| System Discovery | Identify account and system enumeration |
| Archive Creation | Investigate potential data staging activity |

## SOC Investigation Workflow

```mermaid
flowchart TD
    A[Security Event] --> B[Threat Detection]
    B --> C[Alert Triage]
    C --> D[Event Correlation]
    D --> E[Timeline Reconstruction]
    E --> F[IOC Extraction]
    F --> G[Incident Classification]
    G --> H[MITRE ATT&CK Mapping]
    H --> I[Incident Response Planning]
```

## Incident Investigation

### Suspicious PowerShell Execution & Outbound Traffic

A controlled investigation scenario involving suspicious PowerShell execution and repeated outbound connections was analyzed using Sysmon telemetry and firewall records.

The investigation included:

- Process and command-line analysis.
- Parent-child process relationships.
- Process GUID correlation.
- Cross-source timestamp normalization.
- Attack timeline reconstruction.
- Extraction of contextual indicators.
- Incident classification and severity assessment.
- MITRE ATT&CK technique mapping.

| Investigation Outcome | Result |
|---|---|
| Classification | Suspicious execution with possible beaconing |
| Initial Severity | Medium — pending verification |
| Correlation | Endpoint and firewall telemetry |
| Disposition | Controlled synthetic activity |
| Confirmed Compromise | No |

## MITRE ATT&CK Coverage

| Tactic | Technique ID | Technique |
|---|---|---|
| Discovery | T1046 | Network Service Discovery |
| Credential Access | T1110 | Brute Force |
| Execution | T1059.001 | PowerShell |
| Discovery | T1033 | System Owner/User Discovery |
| Discovery | T1016 | System Network Configuration Discovery |
| Discovery | T1087 | Account Discovery |
| Collection | T1560 | Archive Collected Data — Candidate |

Technique mappings are based on observed laboratory behavior and do not independently establish malicious intent or compromise.

## Incident Response

The project incorporates a structured incident response methodology covering preparation, detection and analysis, containment, eradication, recovery, and post-incident review.

Detection, triage, and investigation were performed within the laboratory environment. Subsequent response actions were documented as proposed procedures.

## Technical Documentation

The complete technical report provides:

- Security architecture and configurations.
- Security control validation.
- Detection queries and investigation evidence.
- Event correlation and IOC extraction.
- Incident timeline and classification.
- MITRE ATT&CK mapping.
- Incident response procedures.

**[Read the Technical Report →](./SOC-Threat-Detection-and-Investigation.pdf)**

## Core Competencies

`Security Monitoring` `Threat Detection` `SIEM` `SPL` `Alert Triage` `Log Analysis` `Event Correlation` `Incident Investigation` `IOC Extraction` `Incident Response` `Detection Engineering` `Network Security` `Endpoint Security` `MITRE ATT&CK`

## Project Scope

This project was conducted exclusively in controlled laboratory environments for educational and professional development purposes. Selected investigation scenarios use synthetic security telemetry.

---

### Author

**Ghaidaa Algarni**

Cybersecurity Graduate | SOC & Blue Team

[GitHub](https://github.com/gh1aidaa)
