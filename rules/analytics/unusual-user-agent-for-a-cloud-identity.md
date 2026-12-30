# Unusual user-agent for a cloud identity

ID: analytics/unusual-user-agent-for-a-cloud-identity
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001), Persistence (TA0003), Privilege Escalation (TA0004), Stealth (TA0005)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: OCI Analytics

A cloud identity has executed an API call with an unusual user-agent.

## Goal

Evade detection by using non-standard tools or scripts.

## Response

Examine the recent actions of the user for any abnormal or unauthorized behavior. Verify if the user intentionally used a new device or tool.

## Variation 1: Unusual user-agent for a cloud identity by a compromised AWS access key

Name: Unusual user-agent for a cloud identity by a compromised AWS access key
Severity: Medium
