# Service ticket request with a spoofed sAMAccountName
Sev: Medium
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/service-ticket-request-with-a-spoofed-samaccountname

## Description

A Kerberos service ticket (ST) was requested for an account with a spoofed sAMAccountName.

## Attacker's goals

Elevate privileges from standard domain user to domain admin.

## Investigative actions

Check if the domain controller is patched or vulnerable to the attack. Look for associated sAMAccountName rename events. Follow actions by the account and if it performed a DCSync.
