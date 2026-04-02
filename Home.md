# Security Playbooks

**Security Playbooks** is an open‑source, high‑quality cybersecurity repository featuring **MITRE ATT&CK attack simulations**, **detection engineering rules** (Sigma, YARA, Suricata), **incident response labs**, **log analysis workflows**, and **threat‑hunting playbooks**.  
This project is designed for SOC analysts, blue teamers, threat hunters, and cybersecurity professionals who want to build real-world skills.

This Wiki provides detailed guidance for using, contributing to, and extending the repository.

## About

Security Playbooks is an open-source, educational, and portfolio-focused repository designed for cybersecurity professionals.

It focuses on delivering realistic, MITRE ATT&CK–aligned attack scenarios, detection engineering content, and hands-on labs to help users build practical skills in threat hunting, incident response, and adversary simulation within controlled environments.

The project aims to bridge the gap between theoretical knowledge and real-world security operations by providing structured, reproducible, and practical cybersecurity workflows.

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