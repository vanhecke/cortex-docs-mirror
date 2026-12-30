# First-time directory sync of an on-premises domain user to an existing cloud account

ID: analytics/first-time-directory-sync-of-an-on-premises-domain-user-to-an-existing-cloud-account
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Persistence (TA0003)
Data sources: AzureAD Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics

First-time synchronization of an on-premises domain user with an existing cloud account.

## Goal

Attackers may leverage DirectorySync to move laterally from a compromised on-premise environment into the cloud tenant, allowing them to bypass the cloud's security boundaries and take over high-value cloud identities.

## Response

Check if the cloud account was an administrator (Global Admin, etc.) before this sync. Determine if the on-premise user was recently created or if its 'proxyAddress' attribute was recently modified. Confirm if the organization intended to transition this account from Cloud-Only to Hybrid. Verify the consistency between the on-premises 'ObjectGUID' and the newly assigned 'ImmutableID' in Azure AD.
