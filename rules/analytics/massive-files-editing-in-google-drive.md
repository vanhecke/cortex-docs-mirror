# Massive files editing in Google Drive

ID: analytics/massive-files-editing-in-google-drive
Severity: Informational
Type: analytics
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: Google Workspace Audit Logs
Modules: Identity Threat Module
Tags: Data Detection & Response

A user edited a large amount of files in Google Drive. This behavior may indicate that the data of Google Drive is being modified by a malicious actor.

## Goal

An attacker may edit files in a SaaS service to wipe or encrypt data in the organization.

## Response

Investigate the source account and verify if it was compromised or performed an authorized activity. Review the files that were edited to determine if they contain sensitive or critical data. Monitor the account for any further suspicious actions.

## Variation 1: Massive files editing in Google Drive with suspicious parameters

Name: Massive files editing in Google Drive with suspicious parameters
Severity: Low
Description: A suspicious user edited a large amount of files in Google Drive. This behavior may indicate that the data of Google Drive is being modified by a malicious actor.
