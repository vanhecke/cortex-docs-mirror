# Suspicious sAMAccountName change
Sev: Low
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Account Manipulation (T1098); Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-samaccountname-change

## Description

The name of a machine account was changed to a sAMAccountName with a missing trailing dollar sign.

## Attacker's goals

Elevate privileges from standard domain user to domain admin.

## Investigative actions

Check if the domain controller is patched or vulnerable to the attack. Check if any associated TGTs or service tickets were granted. Follow actions by the account and if it performed a DCSync.

## Variations (fields that differ from the rule above)

### Suspicious sAMAccountName change to DC hostname
Sev: Medium
