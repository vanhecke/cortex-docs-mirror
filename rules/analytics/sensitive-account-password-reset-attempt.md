# Sensitive account password reset attempt
Sev: Informational
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sensitive-account-password-reset-attempt

## Description

An attempt was made to reset a sensitive account's password.

## Attacker's goals

An attacker may attempt to gain access to the account.

## Investigative actions

Verify this action with the user who performed the change.

## Variations (fields that differ from the rule above)

### Sensitive account password reset attempt for the first time
Sev: Low
