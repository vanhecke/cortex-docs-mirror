# Suspicious dNSHostName attribute change to DC name

ID: analytics/suspicious-dnshostname-attribute-change-to-dc-name
Severity: Medium
Type: analytics_bioc
MITRE: Account Manipulation (T1098), Valid Accounts: Domain Accounts (T1078.002)
Tactics: Privilege Escalation (TA0004), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

The dNSHostName attribute of a machine account was changed to a Domain Controller server name.

## Goal

Elevate privileges from standard domain user to domain admin.

## Response

Check if the domain controller is patched or vulnerable to the attack. Check if any associated TGTs or service tickets were granted. Follow actions by the account and if it performed a DCSync.
