# Masquerading as a default local account
Sev: Low
Tactic: Stealth (TA0005); Persistence (TA0003)
Tech: Hide Artifacts: Hidden Users (T1564.002); Valid Accounts: Default Accounts (T1078.001); Masquerading (T1036)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/masquerading-as-a-default-local-account

## Description

A user created a new local account with the name of a default local account, such as Guest and DefaultAccount. An attacker may create a user with these known names to evade detection.

## Attacker's goals

An attacker is attempting to evade detection.

## Investigative actions

Check what rights and permissions were granted to the new user. Verify the action with the user who created the new account. Follow actions and activities of the newly created default account. Monitor the addition of the user to different groups.

## Variations (fields that differ from the rule above)

### Masquerading as a default local account for the first time
Sev: Medium

### Potential masquerading as a power user account

**Description:**
A user created a new local account with the name of a privileged local account. This user does not regularly create accounts. An attacker may create a user with these known names to evade detection.

### Masquerading as a default Administrator account
Sev: Informational
