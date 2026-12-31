# Suspicious dNSHostName attribute change to DC name
Sev: Medium
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Account Manipulation (T1098); Valid Accounts: Domain Accounts (T1078.002)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-dnshostname-attribute-change-to-dc-name

## Description

The dNSHostName attribute of a machine account was changed to a Domain Controller server name.

## Attacker's goals

Elevate privileges from standard domain user to domain admin.

## Investigative actions

Check if the domain controller is patched or vulnerable to the attack. Check if any associated TGTs or service tickets were granted. Follow actions by the account and if it performed a DCSync.
