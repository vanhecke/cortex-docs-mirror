# Large volume of files potentially containing credentials accessed in Google Drive
Sev: Informational
Tactic: Collection (TA0009); Credential Access (TA0006)
Tech: Data from Cloud Storage (T1530); Unsecured Credentials (T1552)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Google Workspace, Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/large-volume-of-files-potentially-containing-credentials-accessed-in-google-drive

## Description

A user accessed a large volume of files potentially containing credentials in Google Drive.

## Attacker's goals

An attacker may attempt to gain unauthorized access by leveraging valid credentials found in Google Drive.

## Investigative actions

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Verify if the user account that accessed the files is authorized to access them. Review the files accessed and whether it was part of a breach or a legitimate activity. Monitor the account for any further suspicious actions.

## Variations (fields that differ from the rule above)

### Possible credential files harvesting in Google Drive
Sev: Low
