# TGT request with a spoofed sAMAccountName - Event log

ID: analytics/tgt-request-with-a-spoofed-samaccountname-event-log
Severity: Medium
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A Kerberos authentication ticket (TGT) was requested for an account with a spoofed sAMAccountName.

## Goal

Elevate privileges from standard domain user to domain admin.

## Response

Check if the domain controller is patched or vulnerable to the attack. Look for associated sAMAccountName rename events. Check if any associated service tickets were granted. Follow actions by the account and if it performed a DCSync.
