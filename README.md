# Security + AI Field Guide

[![Site](https://github.com/stephenbcollins-2025/security-ai-field-guide/actions/workflows/site.yml/badge.svg)](https://github.com/stephenbcollins-2025/security-ai-field-guide/actions/workflows/site.yml)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

**A practical field guide to cybersecurity and AI security: plain-language concepts, copy-ready commands, and how each one applies at work.**

📖 **Read it as a website:** https://stephenbcollins-2025.github.io/security-ai-field-guide/

## Who it's for

- **Business and non-technical teams:** clear explanations of each threat and why it matters to the organization.
- **SOC analysts and engineers:** the exact commands, ports, log locations and procedures.
- **Students and career changers:** one place to study for Security+ and similar exams, organized by topic.

## Contents

| Section | What you'll learn |
|---|---|
| [Using this at work](docs/at-work.md) | Which pages to reach for by role and by task |
| **Foundations** | |
| [Security fundamentals](docs/security-fundamentals.md) | Threats, risk, common attacks, Zero Trust and the SOC |
| [Attack types](docs/attacks.md) | How common attacks work and what defenders do about them |
| [Notable cyber attacks](docs/history.md) | Well-known campaigns and malware families |
| [Cryptography and passwords](docs/cryptography-and-passwords.md) | Encryption, hashing, salting and password auditing |
| [Governance, risk and compliance](docs/governance-risk-compliance.md) | NIST, ISO/IEC, COBIT, SOX, PII and risk metrics |
| [Problem solving](docs/problem-solving.md) | Challenging assumptions and reaching a defensible answer |
| [AI security](docs/ai-security.md) | Prompt injection, the OWASP Top 10 for LLM applications, NIST AI RMF and MITRE ATLAS |
| **Networking** | |
| [Networking](docs/networking.md) | Addressing, protocols, ports, the OSI model, topologies and network attacks |
| **Linux** | |
| [Linux fundamentals](docs/linux-fundamentals.md) | Everyday commands, the filesystem, editors, SSH and shell productivity |
| [Users, groups and permissions](docs/users-groups-permissions.md) | Creating and auditing accounts, sudo, chmod and chown |
| [Text processing](docs/text-processing.md) | grep, sed and AWK for searching logs and text |
| [Logs and scheduling](docs/logs-and-scheduling.md) | /var/log, journalctl, log rotation and cron |
| [Backups and archives](docs/backups-and-archives.md) | tar, gzip, backup strategies and tar wildcard abuse |
| [Bash scripting](docs/bash-scripting.md) | Shebangs, operators, lists, loops and variables |
| **Windows and cloud** | |
| [Windows, Active Directory and cloud](docs/windows-and-cloud.md) | Hardening, Group Policy, PowerShell, AD and Azure |
| **Reference** | |
| [Security tools](docs/tools.md) | Wireshark, Nmap, Nessus, Metasploit, Burp Suite, Splunk, Git and more |
| [Acronyms](docs/acronyms.md) | Security acronyms, A to Z |

## Using this at work

| If you work in… | Start with |
|---|---|
| **SOC / incident response** | [Attack types](docs/attacks.md) → [Logs and scheduling](docs/logs-and-scheduling.md) → [Text processing](docs/text-processing.md) |
| **Cloud security** | [Windows, AD and cloud](docs/windows-and-cloud.md) → [Users, groups and permissions](docs/users-groups-permissions.md) |
| **AI security** | [AI security](docs/ai-security.md) → [Governance, risk and compliance](docs/governance-risk-compliance.md) |
| **GRC / audit** | [Governance, risk and compliance](docs/governance-risk-compliance.md) → [Acronyms](docs/acronyms.md) |
| **Systems administration** | [Linux fundamentals](docs/linux-fundamentals.md) → [Backups and archives](docs/backups-and-archives.md) |

See the full [role and task guide](docs/at-work.md).

## Roadmap

- [x] Remove pasted chatbot text and private links; add a license
- [x] Reorganize into topic pages and publish as a website
- [x] Fix known factual errors and add primary sources (NIST, MITRE ATT&CK, OWASP, IANA, RFCs) to every page
- [ ] Line-by-line review of every page against its sources, and merge overlapping sections
- [x] Add an AI security section: prompt injection, OWASP Top 10 for LLM applications (2025), NIST AI RMF, MITRE ATLAS
- [ ] Expand the AI section with a hands-on lab write-up and detection ideas for AI tool-call logs

## Build the site locally

```bash
pip install mkdocs-material
mkdocs serve
```

## Contributing

Corrections are welcome. Open an issue with the page, what's wrong and a source for the fix.

## License

Text is licensed under [CC BY 4.0](LICENSE). You can share and adapt it with attribution.
