# Massive files editing in Google Drive
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: Google Workspace Audit Logs
DetMods: Identity Threat Module
Tags: Data Detection & Response
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/massive-files-editing-in-google-drive

## Description

A user edited a large amount of files in Google Drive. This behavior may indicate that the data of Google Drive is being modified by a malicious actor.

## Attacker's goals

An attacker may edit files in a SaaS service to wipe or encrypt data in the organization.

## Investigative actions

Investigate the source account and verify if it was compromised or performed an authorized activity. Review the files that were edited to determine if they contain sensitive or critical data. Monitor the account for any further suspicious actions.

## Variations (fields that differ from the rule above)

### Massive files editing in Google Drive with suspicious parameters
Sev: Low

**Description:**
A suspicious user edited a large amount of files in Google Drive. This behavior may indicate that the data of Google Drive is being modified by a malicious actor.
