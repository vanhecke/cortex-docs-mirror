# Cloud activity from a high-risk IP address
Sev: Informational
Tactic: Initial Access (TA0001); Command and Control (TA0011)
Tech: Proxy: Multi-hop Proxy (T1090.003); Valid Accounts (T1078)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: OCI Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-activity-from-a-high-risk-ip-address

## Description

An identity executed a cloud API from a high-risk IP address.

## Attacker's goals

Gain initial access using a compromised identity while obfuscating origin.

## Investigative actions

Verify if the user is authorized to use anonymizing services. Review subsequent actions by the user for suspicious activity. Check for other users accessing from the same IP or tunnel operator.

## Variations (fields that differ from the rule above)

### Cloud activity from an unusual high-risk IP
Sev: Low
