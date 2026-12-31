# Exchange user mailbox forwarding
Sev: Low
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Email Collection: Email Forwarding Rule (T1114.003); Automated Exfiltration (T1020); Email Collection (T1114)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-user-mailbox-forwarding

## Description

A user configured Exchange SMTP forwarding on a mailbox, which forwards all emails sent to that mailbox to a specified recipient.

## Attacker's goals

Leverage a compromised user account to modify a mailbox's settings to forward emails to an external recipient and collect sensitive information.

## Investigative actions

Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Check if the forwarding domain is an unknown external domain. Investigate the IP address associated with the rule. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### Exchange user mailbox forwarding by a delegate user
Sev: Informational

**Description:**
A user configured Exchange SMTP forwarding on a mailbox, which forwards all emails sent to that mailbox to a specified recipient. The user who set the forwarding is a delegated user, who performed this action on behalf of another user.

### Suspicious Exchange user mailbox forwarding
Sev: Medium
