# Suspicious sAMAccountName change

ID: analytics/suspicious-samaccountname-change
Severity: Low
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

The name of a machine account was changed to a sAMAccountName with a missing trailing dollar sign.

## Goal

Elevate privileges from standard domain user to domain admin.

## Response

Check if the domain controller is patched or vulnerable to the attack. Check if any associated TGTs or service tickets were granted. Follow actions by the account and if it performed a DCSync.

## Variation 1: Suspicious sAMAccountName change to DC hostname

Name: Suspicious sAMAccountName change to DC hostname
Severity: Medium
