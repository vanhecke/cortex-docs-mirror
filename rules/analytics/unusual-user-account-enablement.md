# Unusual user account enablement

ID: analytics/unusual-user-account-enablement
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation (T1098)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user enabled an account. This user does not usually enable user accounts.

## Goal

An attacker may enable a user account to gain persistence.

## Response

Investigate the associated enabling event. Check if the user is authorized to enable accounts. Confirm that the account enablement was expected. If the account enablement seems suspicious, address it accordingly by disabling the account again, forcing a password change, or monitoring its activity.

## Variation 1: Unusual sensitive user account enablement

Name: Unusual sensitive user account enablement
Severity: Low
Description: A user enabled a sensitive account. This user does not usually enable user accounts.
