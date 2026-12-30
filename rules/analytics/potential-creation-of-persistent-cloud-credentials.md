# Potential creation of persistent cloud credentials

ID: analytics/potential-creation-of-persistent-cloud-credentials
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001), Forge Web Credentials (T1606), Use Alternate Authentication Material: Application Access Token (T1550.001)
Tactics: Persistence (TA0003), Credential Access (TA0006), Lateral Movement (TA0008)
Data sources: AWS Audit Log
Modules: Cloud

A cloud identity invoked a credential-related persistence operation.

## Goal

Maintain persistence in cloud environments.

## Response

Check what API calls were executed by the identity. Check what resources are affected by this change. Look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account.
