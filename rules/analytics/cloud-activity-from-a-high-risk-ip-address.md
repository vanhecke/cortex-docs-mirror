# Cloud activity from a high-risk IP address

ID: analytics/cloud-activity-from-a-high-risk-ip-address
Severity: Informational
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Command and Control (TA0011)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: OCI Analytics

An identity executed a cloud API from a high-risk IP address.

## Goal

Gain initial access using a compromised identity while obfuscating origin.

## Response

Verify if the user is authorized to use anonymizing services. Review subsequent actions by the user for suspicious activity. Check for other users accessing from the same IP or tunnel operator.

## Variation 1: Cloud activity from an unusual high-risk IP

Name: Cloud activity from an unusual high-risk IP
Severity: Low
