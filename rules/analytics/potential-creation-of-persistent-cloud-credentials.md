# Potential creation of persistent cloud credentials
Sev: Low
Tactic: Persistence (TA0003); Credential Access (TA0006); Lateral Movement (TA0008)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001); Forge Web Credentials (T1606); Use Alternate Authentication Material: Application Access Token (T1550.001)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/potential-creation-of-persistent-cloud-credentials

## Description

A cloud identity invoked a credential-related persistence operation.

## Attacker's goals

Maintain persistence in cloud environments.

## Investigative actions

Check what API calls were executed by the identity. Check what resources are affected by this change. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account.
