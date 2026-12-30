# Suspicious data export via Bulk API in Salesforce

ID: analytics/suspicious-data-export-via-bulk-api-in-salesforce
Severity: Informational
Type: analytics
MITRE: Data from Information Repositories: Customer Relationship Management Software (T1213.004)
Tactics: Collection (TA0009)
Data sources: Salesforce
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce

A user exported data from Salesforce using the Bulk API.

## Goal

Adversaries may leverage the Salesforce Bulk API to extract large volumes of sensitive data from the CRM.

## Response

Identify the user who ran the Bulk API export and verify if this is part of their normal workflow. Analyze the specific SOQL queries that were executed and the data entities they accessed. Review the volume of data exported and check if that data should be accessed by the identity running the export. Validate the source IP address and check for any anomalous login activity.

## Variation 1: Suspicious data export via Bulk API in Salesforce with high volume

Name: Suspicious data export via Bulk API in Salesforce with high volume
Severity: Low
Description: A user exported data from Salesforce using the Bulk API. The bulk API fetched a high volume of data.

## Variation 2: Suspicious data export via Bulk API in Salesforce with risky characteristics

Name: Suspicious data export via Bulk API in Salesforce with risky characteristics
Severity: Low
Description: A user exported data from Salesforce using the Bulk API. The operation was done with risky characteristics.
