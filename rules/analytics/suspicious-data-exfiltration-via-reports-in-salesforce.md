# Suspicious data exfiltration via reports in Salesforce

ID: analytics/suspicious-data-exfiltration-via-reports-in-salesforce
Severity: Informational
Type: analytics
MITRE: Data from Information Repositories: Customer Relationship Management Software (T1213.004)
Tactics: Collection (TA0009)
Data sources: Salesforce
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce

A user accessed a large volume of data via reports in Salesforce.

## Goal

Adversaries may leverage Salesforce reports to extract large volumes of sensitive data from the CRM. By running multiple reports across different entity types, an attacker can systematically harvest customer data, financial records, and other business-critical information.

## Response

Identify the user who used the reports and verify if this is part of their normal workflow. Analyze the specific reports that were run and the data entities they accessed. Review the volume of data accessed and check if that data should be accessed by the identity running the report. Validate the source IP address and check for any anomalous login activity.

## Variation 1: Suspicious data exfiltration via reports in Salesforce with risky parameters

Name: Suspicious data exfiltration via reports in Salesforce with risky parameters
Severity: Low
Description: A user accessed a large volume of data via reports in Salesforce. The operation was done with risky parameters.
