---
title: Using this at work
description: Which pages to reach for in SOC, cloud security, GRC and systems administration work.
---

# Using this at work

These notes are organized around the tasks security teams actually do. Start from your role, or from the task in front of you.

## By role

| Role | What you do day to day | Start with |
|---|---|---|
| **SOC analyst** | Triage alerts, investigate logins and processes, escalate incidents | [Security fundamentals](security-fundamentals.md), [Attack types](attacks.md), [Logs and scheduling](logs-and-scheduling.md), [Text processing](text-processing.md), [Networking](networking.md) |
| **Cloud security engineer** | Harden accounts, review access, watch audit trails | [Windows, Active Directory and cloud](windows-and-cloud.md), [Users, groups and permissions](users-groups-permissions.md), [Cryptography and passwords](cryptography-and-passwords.md) |
| **GRC analyst** | Map controls to frameworks, score risk, collect audit evidence | [Governance, risk and compliance](governance-risk-compliance.md), [Problem solving](problem-solving.md), [Acronyms](acronyms.md) |
| **Systems administrator** | Manage users, schedule jobs, back up and restore data | [Linux fundamentals](linux-fundamentals.md), [Backups and archives](backups-and-archives.md), [Bash scripting](bash-scripting.md) |
| **Business and non-technical teams** | Understand threats, explain risk to leadership, spot phishing | [Attack types](attacks.md), [Notable cyber attacks](history.md), [Security fundamentals](security-fundamentals.md) |

## By task

| Task | Where to look |
|---|---|
| Investigate repeated failed logins | [Brute force](attacks.md#brute-force), [auth.log and /var/log](logs-and-scheduling.md#authlog-and-varlog), [grep](text-processing.md#grep) |
| Check who has admin rights on a Linux host | [Scenario: auditing users and groups](users-groups-permissions.md#scenario-auditing-users-and-groups) |
| Find a malicious scheduled task | [Scheduling with cron](logs-and-scheduling.md#scheduling-with-cron) |
| Test password strength in a lab | [Auditing passwords with John the Ripper](cryptography-and-passwords.md#auditing-passwords-with-john-the-ripper) |
| Explain a framework to an auditor | [ISO/IEC, COBIT and NIST](governance-risk-compliance.md#isoiec-cobit-and-nist) |
| Look up a port during an investigation | [Common ports reference](networking.md#common-ports-reference) |
| Restore files from a backup | [tar diagnostics, listing and restoring](backups-and-archives.md#tar-diagnostics-listing-and-restoring) |
| Brief leadership on a past breach | [Notable cyber attacks](history.md) |

## A note on safety

Run commands on a lab or test system first. Password-cracking and traffic-capture tools are for systems you own or are authorized to test.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-61 Rev. 3, Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [CIS Critical Security Controls v8.1](https://www.cisecurity.org/controls)
