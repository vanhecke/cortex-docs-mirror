# Suspicious data access by user in Salesforce

ID: analytics/suspicious-data-access-by-user-in-salesforce
Severity: Informational
Type: analytics
MITRE: Data from Cloud Storage (T1530)
Tactics: Collection (TA0009)
Data sources: Salesforce
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce

A user accessed an abnormal amount of data in Salesforce.

## Goal

Attackers aim to exfiltrate sensitive CRM data by exploiting authorized API access.

## Response

Identify the user who performed the request and validate it is authorized to do it. Check which objects were accessed by the user and verify it is a normal behavior for it. Determine if the volume of data exceeds the user's historical baseline or documented business purpose. Verify the source IP address of the API calls and check if it from a trusted address.

## Variation 1: Suspicious data access by user in Salesforce with risky characteristics

Name: Suspicious data access by user in Salesforce with risky characteristics
Severity: Low
Description: A user accessed an abnormal amount of data in Salesforce. The operation was done with risky characteristics.

## Variation 2: Suspicious data access by user in Salesforce by Agentforce with risky characteristics

Name: Suspicious data access by user in Salesforce by Agentforce with risky characteristics
Severity: Low
Description: A user accessed an abnormal amount of data in Salesforce. The operation was done with risky characteristics.
