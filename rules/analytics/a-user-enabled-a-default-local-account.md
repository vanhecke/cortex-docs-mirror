# A user enabled a default local account

ID: analytics/a-user-enabled-a-default-local-account
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Default Accounts (T1078.001), Account Manipulation (T1098)
Tactics: Initial Access (TA0001), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user enabled a default local account. Enabling a default account may pose a security risk, as they are often exploited by attackers.

## Goal

An attacker may attempt to gain access to the account and escalate privileges.

## Response

Check what rights and permissions were granted to the user. Verify this action with the user who performed the change. Follow actions and activities of the newly enabled default account.

## Variation 1: A user enabled the Windows DefaultAccount

Name: A user enabled the Windows DefaultAccount
Severity: Low
Description: A user enabled the Windows DefaultAccount. Enabling a default account may pose a security risk, as they are often exploited by attackers.

## Variation 2: A user enabled the Windows default Guest account

Name: A user enabled the Windows default Guest account
Severity: Low
