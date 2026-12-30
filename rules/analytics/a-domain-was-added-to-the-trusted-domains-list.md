# A domain was added to the trusted domains list

ID: analytics/a-domain-was-added-to-the-trusted-domains-list
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685), Domain or Tenant Policy Modification: Trust Modification (T1484.002)
Tactics: Defense Impairment (TA0112)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace

A domain was added to the Google Workspace trusted domains list.

## Goal

An adversary may add a trusted domain to collect and exfiltrate data from their target's organization with less restrictive security controls.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Investigate the new domain in the trusted domains list. Follow further actions done by the account.

## Variation 1: A domain was added to the trusted domains list by a non Google Workspace administrative user

Name: A domain was added to the trusted domains list by a non Google Workspace administrative user

## Variation 2: A domain was added to the trusted domains list from an unusual ASN

Name: A domain was added to the trusted domains list from an unusual ASN
