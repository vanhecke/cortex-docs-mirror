# User moved Exchange sent messages to deleted items
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Indicator Removal: Clear Mailbox Data (T1070.008)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/user-moved-exchange-sent-messages-to-deleted-items

## Description

A user moved sent messages to deleted items in Exchange.

## Attacker's goals

An attacker is attempting to hide newly sent email messages for evasion purposes.

## Investigative actions

Look for signs that the user account and mailboxes are compromised (e.g. abnormal logins, unusual activity). Investigate the IP address associated with the activity. Follow further actions done by the account. Look for unusual email patterns from the affected mailbox (e.g. unusual email contents). Examine the user's email activity history for suspicious behavior.

## Variations (fields that differ from the rule above)

### Sensitive Exchange sent messages moved to deleted items from unusual source
Sev: Low

**Description:**
A user moved sensitive sent messages to deleted items in Exchange.
