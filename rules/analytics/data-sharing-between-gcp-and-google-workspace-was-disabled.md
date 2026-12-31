# Data Sharing between GCP and Google Workspace was disabled
Sev: Informational
Tactic: Stealth (TA0005); Impact (TA0040); Defense Impairment (TA0112)
Tech: Indicator Removal (T1070); Disable or Modify Tools (T1685); Data Manipulation (T1565); Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/data-sharing-between-gcp-and-google-workspace-was-disabled

## Description

An identity has modified data sharing settings between GCP and Google Workspace.

## Attacker's goals

Adversaries may stop audit log events from being sent to remove evidence of their presence or hinder defenses.

## Investigative actions

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check whether Google Workspace audit log events were configured to be sent to Google Cloud. Follow further actions done by the account.

## Variations (fields that differ from the rule above)

### Data Sharing between GCP and Google Workspace was disabled by a suspicious identity
Sev: Low

### Data Sharing between GCP and Google Workspace was disabled by a non Google Workspace administrative user
Sev: Low

### Data Sharing between GCP and Google Workspace was disabled from an unusual ASN
Sev: Low
