# Short-lived user account

ID: analytics/short-lived-user-account
Severity: Low
Type: analytics
MITRE: Valid Accounts (T1078)
Tactics: Stealth (TA0005)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Modules: Identity Analytics

A user was created and deleted within a short period of time.

## Goal

Evasion using a valid account.

## Response

Check the user who created the account and verify the activity. Confirm that the account creation was not accidental.

## Variation 1: Abnormal short-lived user account

Name: Abnormal short-lived user account
Description: A user was observed creating and deleting an account a short time later. This user does not regularly create and delete accounts.

## Variation 2: Short-lived hidden user account

Name: Short-lived hidden user account
Severity: Medium
Description: A user was created with a name that mimics a machine account and later deleted within a short period of time. This may be an attacker's attempt to evade detection.
