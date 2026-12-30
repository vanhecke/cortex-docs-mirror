# Google Marketplace restrictions were modified

ID: analytics/google-marketplace-restrictions-were-modified
Severity: Informational
Type: analytics_bioc
MITRE: Domain or Tenant Policy Modification (T1484)
Tactics: Privilege Escalation (TA0004)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

An identity modified Google Marketplace Restrictions.

## Goal

Malicious Apps can be used to access the organization's Google data.

## Response

Check if the identity intended to perform this action, or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the new settings look suspicious. Follow further actions done by the account.

## Variation 1: Google Marketplace restrictions were modified by a suspicious identity

Name: Google Marketplace restrictions were modified by a suspicious identity
Severity: Low

## Variation 2: Google Marketplace restrictions were modified from an unusual ASN

Name: Google Marketplace restrictions were modified from an unusual ASN
Severity: Low

## Variation 3: Google Marketplace restrictions were modified by a non Google Workspace administrative user

Name: Google Marketplace restrictions were modified by a non Google Workspace administrative user
