# Sensitive Exchange mail sent to external users

ID: analytics/sensitive-exchange-mail-sent-to-external-users
Severity: Informational
Type: analytics
MITRE: Email Collection (T1114), Exfiltration Over Alternative Protocol (T1048)
Tactics: Collection (TA0009), Exfiltration (TA0010)
Data sources: Office 365 Audit
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: O365 DLP Analytics

A user sent sensitive email messages to external users.

## Goal

An attacker is attempting to collect sensitive email information.

## Response

Look for signs that the user account and mailboxes are compromised (e.g. abnormal logins, unusual activity). Follow further actions done by the account. Look for unusual email patterns from the affected mailbox (e.g. unusual email contents). Examine the user's email activity history for suspicious behavior.

## Variation 1: Exchange mail to external account matching high severity DLP rules

Name: Exchange mail to external account matching high severity DLP rules
Severity: Low

## Variation 2: Sensitive Exchange mail sent to an external user

Name: Sensitive Exchange mail sent to an external user
Severity: Low
