# Large volume of files potentially containing credentials accessed in Google Drive

ID: analytics/large-volume-of-files-potentially-containing-credentials-accessed-in-google-drive
Severity: Informational
Type: analytics
MITRE: Data from Cloud Storage (T1530), Unsecured Credentials (T1552)
Tactics: Collection (TA0009), Credential Access (TA0006)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace, Data Detection & Response

A user accessed a large volume of files potentially containing credentials in Google Drive.

## Goal

An attacker may attempt to gain unauthorized access by leveraging valid credentials found in Google Drive.

## Response

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Verify if the user account that accessed the files is authorized to access them. Review the files accessed and whether it was part of a breach or a legitimate activity. Monitor the account for any further suspicious actions.

## Variation 1: Possible credential files harvesting in Google Drive

Name: Possible credential files harvesting in Google Drive
Severity: Low
