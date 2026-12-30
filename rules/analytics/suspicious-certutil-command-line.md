# Suspicious certutil command line

ID: analytics/suspicious-certutil-command-line
Severity: Medium
Type: analytics_bioc
MITRE: System Binary Proxy Execution (T1218), Ingress Tool Transfer (T1105)
Tactics: Command and Control (TA0011), Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

An attacker may use certutil to download malware.

## Goal

An attacker may use certutil to download malware.

## Response

Check whether the URL is benign and if this was a desired behavior as part of its normal execution flow. Check whether the downloaded file is malicious.

## Variation 1: Suspicious certutil command line by an AI agent

Name: Suspicious certutil command line by an AI agent
