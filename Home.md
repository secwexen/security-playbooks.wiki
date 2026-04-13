# Security Playbooks

## About

Security Playbooks is an open-source, educational, and portfolio-focused repository designed for cybersecurity professionals.

It focuses on delivering realistic, MITRE ATT&CK–aligned attack scenarios, detection engineering content, and hands-on labs to help users build practical skills in threat hunting, incident response, and adversary simulation within controlled environments.

The project aims to bridge the gap between theoretical knowledge and real-world security operations by providing structured, reproducible, and practical cybersecurity workflows.

## Overview

Security Playbooks is a structured, MITRE ATT&CK–aligned learning and simulation platform that models real-world Security Operations Center (SOC) workflows. It provides hands-on playbooks, detection rules, and lab scenarios that enable users to analyze, detect, and respond to modern cyber threats in controlled environments.

By integrating attack simulations with detection engineering and incident response processes, the project allows users to move beyond theory and practice end-to-end security operations — from log ingestion and rule execution to investigation, enrichment, and response.

## Features

- **Detection Rules** – Ready-to-use Sigma, YARA, and Suricata rules for threat detection  
- **Attack Scenarios** – MITRE ATT&CK–based simulations (phishing, malware, lateral movement)  
- **Hands-on Labs** – Practical exercises with PoC scripts for controlled environments  
- **Log Analysis Examples** – Sample logs, outputs, and visual artifacts  
- **Documentation & Tools** – Quick Start guides, architecture docs, and helper scripts

## Contents

- **Getting Started**
- **Repository Structure**
- **MITRE ATT&CK Mapping Guide**
- **Detection Rules (Sigma, YARA, Suricata)**
- **Threat Hunting Playbooks**
- **Incident Response Labs**
- **Contribution Guide**

## Getting Started

Security Playbooks is designed for:

- SOC Analysts  
- Threat Hunters  
- Incident Responders  
- Detection Engineers  
- Cybersecurity Students  
- Red/Blue/Purple Teamers  

To begin:

1. Clone the repository  
2. Explore the `playbooks/`, `detection-rules/`, and `labs/` directories  
3. Follow the guides in this Wiki for deeper understanding  

Each folder includes its own README for quick navigation.

## MITRE ATT&CK Mapping Guide

All playbooks and detection rules follow the MITRE ATT&CK framework.

This section explains:

- How techniques are mapped  
- Naming conventions  
- Folder structure  
- Best practices for ATT&CK alignment  

## Detection Rules

This section includes detailed guidance for writing and contributing:

- **Sigma rules**  
- **YARA rules**  
- **Suricata IDS signatures**  

Each rule must include:

- Description  
- MITRE technique ID  
- References  
- Test data

## Threat Hunting Playbooks

Step‑by‑step hunting workflows:

- Hypothesis creation  
- Data sources  
- Query examples  
- Detection logic  
- Validation steps  

These playbooks help analysts perform structured, repeatable hunts.

## Incident Response Labs

Hands‑on labs designed for:

- Malware analysis  
- Lateral movement detection  
- Privilege escalation  
- Persistence mechanisms  
- Log analysis  

Each lab includes:

- Scenario description  
- Required tools  
- Step‑by‑step instructions  
- Expected findings  

## Contribution Guide

We welcome high‑quality contributions.

Before contributing:

1. Read the **[CONTRIBUTING.md](https://github.com/secwexen/security-playbooks/blob/main/CONTRIBUTING.md)** file  
2. Open an issue to discuss your idea  
3. Follow the project’s structure and standards  

Accepted contributions include:

- New playbooks  
- Detection rules  
- Lab scenarios  
- Documentation improvements  

## External References

- **MITRE ATT&CK Framework** — [https://attack.mitre.org](https://attack.mitre.org)  
- **NIST Cybersecurity Framework** — [https://www.nist.gov/cyberframework](https://www.nist.gov/cyberframework)  
- **OWASP Security Projects** — [https://owasp.org](https://owasp.org)  
- **Microsoft Security Research** — [https://www.microsoft.com/en-us/security/blog/](https://www.microsoft.com/en-us/security/blog/)  
- **Google Red Team** — [https://redteam.google/](https://redteam.google/)  
- **Elastic Security Labs** — [https://www.elastic.co/security-labs](https://www.elastic.co/security-labs)  
- **Sigma HQ** — [https://github.com/SigmaHQ/sigma](https://github.com/SigmaHQ/sigma)  