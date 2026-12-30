# Masquerading as a default local account

ID: analytics/masquerading-as-a-default-local-account
Severity: Low
Type: analytics_bioc
MITRE: Hide Artifacts: Hidden Users (T1564.002), Valid Accounts: Default Accounts (T1078.001), Masquerading (T1036)
Tactics: Stealth (TA0005), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user created a new local account with the name of a default local account, such as Guest and DefaultAccount. An attacker may create a user with these known names to evade detection.

## Goal

An attacker is attempting to evade detection.

## Response

Check what rights and permissions were granted to the new user. Verify the action with the user who created the new account. Follow actions and activities of the newly created default account. Monitor the addition of the user to different groups.

## Variation 1: Masquerading as a default local account for the first time

Name: Masquerading as a default local account for the first time
Severity: Medium

## Variation 2: Potential masquerading as a power user account

Name: Potential masquerading as a power user account
Description: A user created a new local account with the name of a privileged local account. This user does not regularly create accounts. An attacker may create a user with these known names to evade detection.

## Variation 3: Masquerading as a default Administrator account

Name: Masquerading as a default Administrator account
Severity: Informational
