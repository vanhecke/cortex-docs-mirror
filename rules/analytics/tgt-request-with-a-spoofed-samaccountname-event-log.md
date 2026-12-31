# TGT request with a spoofed sAMAccountName - Event log
Sev: Medium
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 3 Hours
src: analytics-alerts/alerts-by-name/tgt-request-with-a-spoofed-samaccountname-event-log

## Description

A Kerberos authentication ticket (TGT) was requested for an account with a spoofed sAMAccountName.

## Attacker's goals

Elevate privileges from standard domain user to domain admin.

## Investigative actions

Check if the domain controller is patched or vulnerable to the attack. Look for associated sAMAccountName rename events. Check if any associated service tickets were granted. Follow actions by the account and if it performed a DCSync.
