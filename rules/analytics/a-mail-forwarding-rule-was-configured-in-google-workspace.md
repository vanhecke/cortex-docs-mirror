# A mail forwarding rule was configured in Google Workspace
Sev: Medium
Tactic: Collection (TA0009); Exfiltration (TA0010)
Tech: Email Collection: Email Forwarding Rule (T1114.003); Automated Exfiltration (T1020); Email Collection (T1114)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/a-mail-forwarding-rule-was-configured-in-google-workspace

## Description

A rule was set up to forward emails outside the Google Workspace domain.

## Attacker's goals

Adversaries may abuse email forwarding rules to monitor the activities of a victim, steal information, and further gain intelligence on the victim or the victim's organization to use as part of further exploits or operations. Furthermore, email forwarding rules can allow adversaries to maintain persistent access to victim's emails even after compromised credentials are reset by administrators.

## Investigative actions

Check if the identity intended to preform this action, * and look for signs that the user account and mailbox are compromised (e.g. abnormal logins, unusual activity). Check if the forwarding domain is an unknown external domain and look up its reputation. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### A mail forwarding rule was configured in Google Workspace to an uncommon domain
Sev: High
