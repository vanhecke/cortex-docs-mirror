# Suspicious data exfiltration via reports in Salesforce
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories: Customer Relationship Management Software (T1213.004)
ReqData: Salesforce
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-data-exfiltration-via-reports-in-salesforce

## Description

A user accessed a large volume of data via reports in Salesforce.

## Attacker's goals

Adversaries may leverage Salesforce reports to extract large volumes of sensitive data from the CRM. By running multiple reports across different entity types, an attacker can systematically harvest customer data, financial records, and other business-critical information.

## Investigative actions

Identify the user who used the reports and verify if this is part of their normal workflow. Analyze the specific reports that were run and the data entities they accessed. Review the volume of data accessed and check if that data should be accessed by the identity running the report. Validate the source IP address and check for any anomalous login activity.

## Variations (fields that differ from the rule above)

### Suspicious data exfiltration via reports in Salesforce with risky parameters
Sev: Low

**Description:**
A user accessed a large volume of data via reports in Salesforce. The operation was done with risky parameters.
