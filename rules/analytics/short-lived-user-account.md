# Short-lived user account
Sev: Low
Tactic: Stealth (TA0005)
Tech: Valid Accounts (T1078)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/short-lived-user-account

## Description

A user was created and deleted within a short period of time.

## Attacker's goals

Evasion using a valid account.

## Investigative actions

Check the user who created the account and verify the activity. Confirm that the account creation was not accidental.

## Variations (fields that differ from the rule above)

### Abnormal short-lived user account

**Description:**
A user was observed creating and deleting an account a short time later. This user does not regularly create and delete accounts.

### Short-lived hidden user account
Sev: Medium

**Description:**
A user was created with a name that mimics a machine account and later deleted within a short period of time. This may be an attacker's attempt to evade detection.
