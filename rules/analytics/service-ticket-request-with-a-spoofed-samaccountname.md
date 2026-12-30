# Service ticket request with a spoofed sAMAccountName

ID: analytics/service-ticket-request-with-a-spoofed-samaccountname
Severity: Medium
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts (T1078)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A Kerberos service ticket (ST) was requested for an account with a spoofed sAMAccountName.

## Goal

Elevate privileges from standard domain user to domain admin.

## Response

Check if the domain controller is patched or vulnerable to the attack. Look for associated sAMAccountName rename events. Follow actions by the account and if it performed a DCSync.
