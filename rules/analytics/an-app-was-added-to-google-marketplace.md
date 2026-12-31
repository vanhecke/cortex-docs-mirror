# An app was added to Google Marketplace
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Remote Access Tools (T1219)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-app-was-added-to-google-marketplace

## Description

An app was added to the Google Workspace Marketplace.

## Attacker's goals

An adversary may add a malicious application to an organization's Google Workspace domain to maintain a presence in their target's organization and steal data.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Investigate the new app that was added to Google workspace Marketplace. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### An app was added to Google Marketplace by a non-administrative identity

### An app was added to Google Marketplace from an unusual ASN
Sev: Low

### An unusual app was added to Google Marketplace
Sev: Low
