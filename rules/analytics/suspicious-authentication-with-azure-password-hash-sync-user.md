# Suspicious authentication with Azure Password Hash Sync user
Sev: Medium
Tactic: Initial Access (TA0001); Stealth (TA0005); Defense Impairment (TA0112)
Tech: Valid Accounts (T1078); Modify Authentication Process: Hybrid Identity (T1556.007)
ReqData: AzureAD
DetMods: Identity Analytics
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-authentication-with-azure-password-hash-sync-user

## Description

Authentication to an unusual authentication target was performed by the Azure AD Password Hash Sync user.

## Attacker's goals

The attacker may be attempting to exploit a PHS user, the attacker wants to escalate and abuse this user, to get access to all the user's hashes.

## Investigative actions

Follow further actions done by the account.
