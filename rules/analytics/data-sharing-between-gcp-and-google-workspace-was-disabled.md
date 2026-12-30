# Data Sharing between GCP and Google Workspace was disabled

ID: analytics/data-sharing-between-gcp-and-google-workspace-was-disabled
Severity: Informational
Type: analytics_bioc
MITRE: Indicator Removal (T1070), Disable or Modify Tools (T1685), Data Manipulation (T1565), Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Stealth (TA0005), Impact (TA0040), Defense Impairment (TA0112)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection, Email
Tags: Google Workspace

An identity has modified data sharing settings between GCP and Google Workspace.

## Goal

Adversaries may stop audit log events from being sent to remove evidence of their presence or hinder defenses.

## Response

Check if the identity intended to perform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity). Check whether Google Workspace audit log events were configured to be sent to Google Cloud. Follow further actions done by the account.

## Variation 1: Data Sharing between GCP and Google Workspace was disabled by a suspicious identity

Name: Data Sharing between GCP and Google Workspace was disabled by a suspicious identity
Severity: Low

## Variation 2: Data Sharing between GCP and Google Workspace was disabled by a non Google Workspace administrative user

Name: Data Sharing between GCP and Google Workspace was disabled by a non Google Workspace administrative user
Severity: Low

## Variation 3: Data Sharing between GCP and Google Workspace was disabled from an unusual ASN

Name: Data Sharing between GCP and Google Workspace was disabled from an unusual ASN
Severity: Low
