# An identity was granted permissions to manage user access to Azure resources
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Valid Accounts: Cloud Accounts (T1078.004); Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access (T1548.005)
ReqData: Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-identity-was-granted-permissions-to-manage-user-access-to-azure-resources

## Description

An identity was granted the User Access Administrator permission at the tenant scope.

## Attacker's goals

Elevate permission to gain access to all Azure Subscriptions.

## Investigative actions

Verify whether the identity should be making this action.* Check what additional API calls were made by the identity.
