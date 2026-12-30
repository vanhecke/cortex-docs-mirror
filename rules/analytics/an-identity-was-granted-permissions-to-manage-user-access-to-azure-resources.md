# An identity was granted permissions to manage user access to Azure resources

ID: analytics/an-identity-was-granted-permissions-to-manage-user-access-to-azure-resources
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004), Abuse Elevation Control Mechanism: Temporary Elevated Cloud Access (T1548.005)
Tactics: Privilege Escalation (TA0004)
Data sources: Azure Audit Log
Modules: Cloud

An identity was granted the User Access Administrator permission at the tenant scope.

## Goal

Elevate permission to gain access to all Azure Subscriptions.

## Response

Verify whether the identity should be making this action.* Check what additional API calls were made by the identity.
