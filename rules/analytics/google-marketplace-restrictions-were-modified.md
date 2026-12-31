# Google Marketplace restrictions were modified
Sev: Informational
Tactic: Privilege Escalation (TA0004)
Tech: Domain or Tenant Policy Modification (T1484)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/google-marketplace-restrictions-were-modified

## Description

An identity modified Google Marketplace Restrictions.

## Attacker's goals

Malicious Apps can be used to access the organization's Google data.

## Investigative actions

Check if the identity intended to perform this action, or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the new settings look suspicious. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### Google Marketplace restrictions were modified by a suspicious identity
Sev: Low

### Google Marketplace restrictions were modified from an unusual ASN
Sev: Low

### Google Marketplace restrictions were modified by a non Google Workspace administrative user
