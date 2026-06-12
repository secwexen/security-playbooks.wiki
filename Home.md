# Security Playbooks

## About

**Security Playbooks is an open-source, educational repository designed for cybersecurity professionals.**

It focuses on delivering realistic, MITRE ATT&CK–aligned attack scenarios, detection engineering content, and hands-on labs to help users build practical skills in threat hunting, incident response, and adversary simulation within controlled environments.

The project aims to bridge the gap between theoretical knowledge and real-world security operations by providing structured, reproducible, and practical cybersecurity workflows.

## Who Is This For

Security Playbooks is intended for cybersecurity professionals who want to practice, analyze, and understand real-world cyber threats in a structured and controlled environment.

- **SOC Analysts** – Perform alert triage, log analysis, and incident investigation  
- **Threat Hunters** – Conduct hypothesis-driven hunts and analyze adversary behavior  
- **Blue Team Engineers** – Build, test, and optimize detection rules (Sigma, YARA, Suricata)  
- **Cybersecurity Professionals** – Gain hands-on experience and develop practical expertise  
- **Red Teamers (Lab Use Only)** – Emulate adversary techniques in controlled, isolated environments

## Features

- **Detection Rules** – Ready-to-use Sigma, YARA, and Suricata rules for threat detection  
- **Attack Scenarios** – MITRE ATT&CK–based simulations (phishing, malware, lateral movement)  
- **Hands-on Labs** – Practical exercises with PoC scripts for controlled environments  
- **Log Analysis Examples** – Sample logs, outputs, and visual artifacts  
- **Documentation & Tools** – Quick Start guides, architecture docs, and helper scripts 

## Installation

### Supported Operating Systems

- Linux (primary, recommended)  
- Windows (WSL2 recommended)  
- macOS (Docker or native Python supported)

### Requirements

- Python 3.11+  
- Docker  
- YAML-based configuration system  
- JSON data structures  
- Sigma, YARA, Suricata, KQL rule formats  
- Bash / Make (for automation)

## Quick Start

```bash
# Clone repository
git clone https://github.com/secwexen/security-playbooks.git
cd security-playbooks

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt

# Install dev dependencies
pip install -r dev-requirements.txt
```

For full details, refer to the [Quick Start](https://github.com/secwexen/security-playbooks/blob/main/docs/getting-started/quickstart.md) file.

## License

Copyright © 2026 secwexen.

This project is licensed under the **MIT License**.  
See the [LICENSE](https://github.com/secwexen/security-playbooks/blob/main/LICENSE) file for full details.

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