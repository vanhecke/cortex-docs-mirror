# Exchange mailbox delegation permissions added

ID: analytics/exchange-mailbox-delegation-permissions-added
Severity: Informational
Type: analytics
MITRE: Account Manipulation: Additional Email Delegate Permissions (T1098.002)
Tactics: Persistence (TA0003)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user added delegation permissions to an Exchange mailbox.

## Goal

Add delegation permissions to a mailbox for persistence reasons.

## Response

Look for signs that the user account and mailboxes are compromised (e.g. abnormal logins, unusual activity). Investigate the IP address associated with the activity. Follow further actions done by the account. Look for unusual email patterns from the affected mailbox (e.g. unusual email contents).

## Variation 1: Addition of Exchange mailbox delegation permissions with suspicious characteristics

Name: Addition of Exchange mailbox delegation permissions with suspicious characteristics
Severity: Low
