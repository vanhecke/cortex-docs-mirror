# Suspicious authentication with Azure Password Hash Sync user

ID: analytics/suspicious-authentication-with-azure-password-hash-sync-user
Severity: Medium
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Modify Authentication Process: Hybrid Identity (T1556.007)
Tactics: Initial Access (TA0001), Stealth (TA0005), Defense Impairment (TA0112)
Data sources: AzureAD
Modules: Identity Analytics
Tags: Non-Human Identity Analytics

Authentication to an unusual authentication target was performed by the Azure AD Password Hash Sync user.

## Goal

The attacker may be attempting to exploit a PHS user, the attacker wants to escalate and abuse this user, to get access to all the user's hashes.

## Response

Follow further actions done by the account.
