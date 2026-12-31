# Suspicious data exfiltration via list views in Salesforce
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories: Customer Relationship Management Software (T1213.004)
ReqData: Salesforce
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-data-exfiltration-via-list-views-in-salesforce

## Description

A user exfiltrated data from Salesforce list views using API.

## Attacker's goals

Adversaries may leverage the Salesforce ListView API to systematically scrape data from views. By programmatically iterating over multiple list views, an attacker can extract large volumes of customer data, financial records, and other business-critical information.

## Investigative actions

Identify the user who accessed the list views via API and verify if this is part of their normal workflow. Analyze the specific list views that were accessed and the data entities they contain. Review the volume of data accessed and check if that data should be accessed by the identity running the API calls. Validate the source IP address and check for any anomalous login activity. Check if the user normally uses the API to access Salesforce data.

## Variations (fields that differ from the rule above)

### Suspicious data exfiltration via list views in Salesforce with risky characteristics
Sev: Low

**Description:**
A user exfiltrated data from Salesforce list views using API. The operation was done with risky characteristics.
