# Unusual user-agent for a cloud identity
Sev: Informational
Tactic: Initial Access (TA0001); Persistence (TA0003); Privilege Escalation (TA0004); Stealth (TA0005)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: OCI Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-user-agent-for-a-cloud-identity

## Description

A cloud identity has executed an API call with an unusual user-agent.

## Attacker's goals

Evade detection by using non-standard tools or scripts.

## Investigative actions

Examine the recent actions of the user for any abnormal or unauthorized behavior. Verify if the user intentionally used a new device or tool.

## Variations (fields that differ from the rule above)

### Unusual user-agent for a cloud identity by a compromised AWS access key
Sev: Medium
