# Sensitive Exchange mail sent to external users
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Email Collection (T1114); Exfiltration Over Alternative Protocol (T1048)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: O365 DLP Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sensitive-exchange-mail-sent-to-external-users

## Description

A user sent sensitive email messages to external users.

## Attacker's goals

An attacker is attempting to collect sensitive email information.

## Investigative actions

Look for signs that the user account and mailboxes are compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account. Look for unusual email patterns from the affected mailbox (e.g. unusual email contents). Examine the user's email activity history for suspicious behavior.

## Variations (fields that differ from the rule above)

### Exchange mail to external account matching high severity DLP rules
Sev: Low

### Sensitive Exchange mail sent to an external user
Sev: Low
