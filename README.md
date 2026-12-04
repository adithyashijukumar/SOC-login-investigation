# SOC Analyst Project 01 – Windows Login Investigation

## Project Overview
This project demonstrates a simulated Tier 1 SOC Analyst investigation of suspicious authentication activity on a Windows 11 endpoint.

## Tools Used
- Windows 11
- Windows Event Viewer
- Notepad
- GitHub

## Objectives
- Identify failed login attempts.
- Analyse Windows security events.
- Investigate the source IP address.
- Correlate authentication events.
- Document investigation findings.

## Investigation Findings

| Event ID | Description | Time |
|---|---|---|
| 4625 | Failed login | 11:24:42 |
| 4624 | Successful login | 11:24:48 |

The failed login recorded a source IP address of 127.0.0.1, indicating a local origin. A successful login was recorded six seconds later.

The findings are consistent with authorised simulation activity, although the failed event did not identify the target account.

## Incident Classification
- Severity: Low
- Classification: Benign simulated activity
- Escalation: Not required

## Skills Demonstrated
- Security log analysis
- Authentication monitoring
- Event correlation
- IP address analysis
- Incident triage
- Evidence collection
- Incident reporting
- Sensitive data sanitisation

## Project Documentation
The repository contains an incident report and sanitised authentication evidence.

## Disclaimer
This project was conducted in an authorised personal lab environment for educational purposes.
