# Exchange inbox forwarding rule configured
Sev: Informational
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Email Collection: Email Forwarding Rule (T1114.003); Automated Exfiltration (T1020); Email Collection (T1114)
ReqData: Office 365 Audit
DetMods: Identity Threat Module, SaaS Threat Detection, Email
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/exchange-inbox-forwarding-rule-configured

## Description

A user configured an Exchange inbox forwarding rule, which forwards emails that meet specific conditions.

## Attacker's goals

Create an inbox rule using a compromised user account to automatically forward emails containing specific conditions to an external recipient.

## Investigative actions

Check what conditions are met in the inbox rule (e.g. specific keywords in the subject or body). Determine if any of the conditions and keywords look suspicious. Look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Check if the forwarding domain is an unknown external domain and look up its reputation. Investigate the IP address associated with the rule. Follow further actions done by the account. Check for a possible phishing campaign on the organization. Look for emails sent to this recipient by other users.

## Variations (fields that differ from the rule above)

### Exchange inbox forwarding rule configured by a delegate user

**Description:**
A user configured an Exchange inbox forwarding rule, which forwards emails that meet specific conditions. The user who set the forwarding is a delegated user, who performed this action on behalf of another user.

### Suspicious Exchange inbox forwarding rule configured
Sev: Medium

### External Exchange inbox forwarding rule configured
Sev: Low

**Description:**
A user configured an Exchange inbox forwarding rule, which forwards emails that meet specific conditions. The rule forwards emails to a public domain, which may be a sign of compromise.
