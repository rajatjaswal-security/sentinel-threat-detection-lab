# Microsoft Sentinel Threat Detection Lab

## Project Overview

This project demonstrates a hands-on Microsoft Sentinel security monitoring lab focused on log collection, KQL detection development, alert triage, incident investigation, and defensive security documentation.

The lab was created to strengthen practical skills in SIEM operations, threat detection, Microsoft Defender XDR, MITRE ATT&CK mapping, and incident response workflows.

## Objectives

- Configure a Microsoft Sentinel lab environment
- Connect and analyze security-relevant log sources
- Develop and test KQL detection queries
- Create analytics rules and simulated incidents
- Investigate alerts using a structured workflow
- Map selected detections to MITRE ATT&CK techniques
- Document findings, false positives, and remediation recommendations

## Technologies Used

- Microsoft Sentinel
- Microsoft Defender XDR
- Microsoft Azure
- Log Analytics Workspace
- Kusto Query Language
- Windows Security Logs
- Microsoft Entra ID
- MITRE ATT&CK
- PowerShell
- Python

## Lab Architecture

```text
Windows / Identity / Network Logs
              |
              v
     Log Analytics Workspace
              |
              v
       Microsoft Sentinel
              |
              v
       KQL Detection Rules
              |
              v
      Alerts and Incidents
              |
              v
 Investigation and Response
