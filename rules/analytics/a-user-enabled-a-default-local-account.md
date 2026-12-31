# A user enabled a default local account
Sev: Informational
Tactic: Initial Access (TA0001); Persistence (TA0003)
Tech: Valid Accounts: Default Accounts (T1078.001); Account Manipulation (T1098)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-user-enabled-a-default-local-account

## Description

A user enabled a default local account. Enabling a default account may pose a security risk, as they are often exploited by attackers.

## Attacker's goals

An attacker may attempt to gain access to the account and escalate privileges.

## Investigative actions

Check what rights and permissions were granted to the user. Verify this action with the user who performed the change. Follow actions and activities of the newly enabled default account.

## Variations (fields that differ from the rule above)

### A user enabled the Windows DefaultAccount
Sev: Low

**Description:**
A user enabled the Windows DefaultAccount. Enabling a default account may pose a security risk, as they are often exploited by attackers.

### A user enabled the Windows default Guest account
Sev: Low
