# Exchange mailbox delegation permissions added
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Email Delegate Permissions (T1098.002)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: 4 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-mailbox-delegation-permissions-added

## Description

A user added delegation permissions to an Exchange mailbox.

## Attacker's goals

Add delegation permissions to a mailbox for persistence reasons.

## Investigative actions

Look for signs that the user account and mailboxes are compromised (e.g. abnormal logins, unusual activity). Investigate the IP address associated with the activity. Follow further actions done by the account. Look for unusual email patterns from the affected mailbox (e.g. unusual email contents).

## Variations (fields that differ from the rule above)

### Addition of Exchange mailbox delegation permissions with suspicious characteristics
Sev: Low
