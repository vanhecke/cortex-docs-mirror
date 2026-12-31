# A GCP service account was delegated domain-wide authority in Google Workspace
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Domain or Tenant Policy Modification (T1484)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/a-gcp-service-account-was-delegated-domain-wide-authority-in-google-workspace

## Description

A Google Workspace admin has enabled domain-wide delegation to a GCP service account.

## Attacker's goals

Malicious Apps can be used to access the organization's Google data.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check if the new settings look suspicious. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### A Google Workspace admin has enabled domain-wide delegation to a GCP service account and granted him access to a sensitive scope
Sev: Medium
