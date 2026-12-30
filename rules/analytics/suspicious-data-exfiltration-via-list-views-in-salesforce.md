# Suspicious data exfiltration via list views in Salesforce

ID: analytics/suspicious-data-exfiltration-via-list-views-in-salesforce
Severity: Informational
Type: analytics
MITRE: Data from Information Repositories: Customer Relationship Management Software (T1213.004)
Tactics: Collection (TA0009)
Data sources: Salesforce
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce

A user exfiltrated data from Salesforce list views using API.

## Goal

Adversaries may leverage the Salesforce ListView API to systematically scrape data from views. By programmatically iterating over multiple list views, an attacker can extract large volumes of customer data, financial records, and other business-critical information.

## Response

Identify the user who accessed the list views via API and verify if this is part of their normal workflow. Analyze the specific list views that were accessed and the data entities they contain. Review the volume of data accessed and check if that data should be accessed by the identity running the API calls. Validate the source IP address and check for any anomalous login activity. Check if the user normally uses the API to access Salesforce data.

## Variation 1: Suspicious data exfiltration via list views in Salesforce with risky characteristics

Name: Suspicious data exfiltration via list views in Salesforce with risky characteristics
Severity: Low
Description: A user exfiltrated data from Salesforce list views using API. The operation was done with risky characteristics.
