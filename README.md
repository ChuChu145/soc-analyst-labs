# SOC Analyst Labs & Security Investigations

A curated collection of hands-on SOC labs and simulated investigations. Each linked report documents the context, analysis, findings and lessons learned; many contain screenshots of the original evidence.

## Start here

| Project | Recruiter-relevant skills |
| --- | --- |
| [SIEM Alert Triage](./Labs/siem-alert-triage-report.md) | Three alerts: prioritisation, context, investigation and classification. |
| [Splunk Network Log Onboarding & Normalisation](./case-studies/splunk-network-log-normalisation/README.md) | Log ingestion, event parsing, regex, indexed fields and data quality. Spoiler-free case study. |
| [Phishing Infrastructure Investigation](./case-studies/Phishing-Infrastructure-Investigation.md) | Decode suspicious content, investigate a credential-harvesting campaign, extract IOCs and map ATT&CK techniques. |
| [Malware Triage](./case-studies/Malware-Triage.md) | Static PE analysis, strings, decoding, endpoint alert correlation and recommendations. |

## Browse by investigation type

| Area | Project | Focus |
| --- | --- | --- |
| SIEM / detection | [SIEM Alert Triage](./Labs/siem-alert-triage-report.md) | Alert handling and evidence-based decisions |
| SIEM / data quality | [Splunk Network Log Onboarding](./case-studies/splunk-network-log-normalisation/README.md) | Usable events and searchable fields |
| Endpoint | [Suspicious Updater Malware Triage](./case-studies/Malware-Triage.md) | PE analysis, indicators and endpoint alerts |
| Phishing | [Phishing Infrastructure Investigation](./case-studies/Phishing-Infrastructure-Investigation.md) | Malicious infrastructure, artefacts and credential harvesting |
| Phishing | [Phishing Email Investigation](./case-studies/Phishing-Email-Investigation.md) | Email headers, attachment hashes and reputation |
| Network | [SMTP PCAP Analysis](./case-studies/PCAP-Analysis.md) | Wireshark, SMTP responses and email attachment identification |
| Network / SIEM | [Malicious URL Connection Attempt](./case-studies/malicious-url-blocked.md) | Blocked web traffic, threat intelligence and impact assessment |
| Identity and access | [Active Directory User Management](./Labs/active-directory-user-management.md) | Delegated permissions, password policies and PowerShell |

[Case study index](./case-studies/README.md)

## Related portfolio work

- [AI SOC Triage Agent](https://github.com/ChuChu145/ai-soc-triage-agent) — a Python/LLM prototype for producing structured case reports from synthetic Windows logs.
- [Incident Response Notes](https://github.com/ChuChu145/Incident-Response-Notes) — anonymised professional operational incident-handling experience.
- [Back to my GitHub profile](https://github.com/ChuChu145)

## Scope

These are simulated training investigations, not claims of production cybersecurity incident response. Findings and classifications reflect the evidence available in each exercise. The Splunk assessment is intentionally spoiler-free.
