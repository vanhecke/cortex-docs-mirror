# Massive files download in Salesforce
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Cloud Storage (T1530)
ReqData: Salesforce
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Data Detection & Response, Salesforce
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/massive-files-download-in-salesforce

## Description

A user downloaded a large amount of data in Salesforce. This behavior may indicate that the data is being exfiltrated.

## Attacker's goals

An attacker may download files from a SaaS service to exfiltrate sensitive data.

## Investigative actions

Check for signs of account compromise, such as abnormal login activity or unusual behavior. Review the files that were downloaded to determine if they contain sensitive data. Verify if the user account that downloaded the files is authorized to access them. Analyze the file types that were downloaded. Monitor the account for any further suspicious actions.

## Variations (fields that differ from the rule above)

### Massive files download in Salesforce with suspicious characteristics
Sev: Low

**Description:**
A suspicious user downloaded a large amount of data in Salesforce. This behavior may indicate that the data is being exfiltrated.
