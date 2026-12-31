# First-time directory sync of an on-premises domain user to an existing cloud account
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Valid Accounts (T1078)
ReqData: AzureAD Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/first-time-directory-sync-of-an-on-premises-domain-user-to-an-existing-cloud-account

## Description

First-time synchronization of an on-premises domain user with an existing cloud account.

## Attacker's goals

Attackers may leverage DirectorySync to move laterally from a compromised on-premise environment into the cloud tenant, allowing them to bypass the cloud's security boundaries and take over high-value cloud identities.

## Investigative actions

Check if the cloud account was an administrator (Global Admin, etc.) before this sync. Determine if the on-premise user was recently created or if its 'proxyAddress' attribute was recently modified. Confirm if the organization intended to transition this account from Cloud-Only to Hybrid. Verify the consistency between the on-premises 'ObjectGUID' and the newly assigned 'ImmutableID' in Azure AD.
