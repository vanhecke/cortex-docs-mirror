# Suspicious data export via Bulk API in Salesforce
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories: Customer Relationship Management Software (T1213.004)
ReqData: Salesforce
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-data-export-via-bulk-api-in-salesforce

## Description

A user exported data from Salesforce using the Bulk API.

## Attacker's goals

Adversaries may leverage the Salesforce Bulk API to extract large volumes of sensitive data from the CRM.

## Investigative actions

Identify the user who ran the Bulk API export and verify if this is part of their normal workflow. Analyze the specific SOQL queries that were executed and the data entities they accessed. Review the volume of data exported and check if that data should be accessed by the identity running the export. Validate the source IP address and check for any anomalous login activity.

## Variations (fields that differ from the rule above)

### Suspicious data export via Bulk API in Salesforce with high volume
Sev: Low

**Description:**
A user exported data from Salesforce using the Bulk API. The bulk API fetched a high volume of data.

### Suspicious data export via Bulk API in Salesforce with risky characteristics
Sev: Low

**Description:**
A user exported data from Salesforce using the Bulk API. The operation was done with risky characteristics.
