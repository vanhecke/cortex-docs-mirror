# A domain was added to the trusted domains list
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685); Domain or Tenant Policy Modification: Trust Modification (T1484.002)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-domain-was-added-to-the-trusted-domains-list

## Description

A domain was added to the Google Workspace trusted domains list.

## Attacker's goals

An adversary may add a trusted domain to collect and exfiltrate data from their target's organization with less restrictive security controls.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Investigate the new domain in the trusted domains list. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### A domain was added to the trusted domains list by a non Google Workspace administrative user

### A domain was added to the trusted domains list from an unusual ASN
