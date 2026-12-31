# Unusual user account enablement
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation (T1098)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-user-account-enablement

## Description

A user enabled an account. This user does not usually enable user accounts.

## Attacker's goals

An attacker may enable a user account to gain persistence.

## Investigative actions

Investigate the associated enabling event. Check if the user is authorized to enable accounts. Confirm that the account enablement was expected. If the account enablement seems suspicious, address it accordingly by disabling the account again, forcing a password change, or monitoring its activity.

## Variations (fields that differ from the rule above)

### Unusual sensitive user account enablement
Sev: Low

**Description:**
A user enabled a sensitive account. This user does not usually enable user accounts.
