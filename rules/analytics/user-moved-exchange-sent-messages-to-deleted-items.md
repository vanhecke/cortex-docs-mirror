# User moved Exchange sent messages to deleted items

ID: analytics/user-moved-exchange-sent-messages-to-deleted-items
Severity: Informational
Type: analytics
MITRE: Indicator Removal: Clear Mailbox Data (T1070.008)
Tactics: Stealth (TA0005)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email

A user moved sent messages to deleted items in Exchange.

## Goal

An attacker is attempting to hide newly sent email messages for evasion purposes.

## Response

Look for signs that the user account and mailboxes are compromised (e.g. abnormal logins, unusual activity). Investigate the IP address associated with the activity. Follow further actions done by the account. Look for unusual email patterns from the affected mailbox (e.g. unusual email contents). Examine the user's email activity history for suspicious behavior.

## Variation 1: Sensitive Exchange sent messages moved to deleted items from unusual source

Name: Sensitive Exchange sent messages moved to deleted items from unusual source
Severity: Low
Description: A user moved sensitive sent messages to deleted items in Exchange.
