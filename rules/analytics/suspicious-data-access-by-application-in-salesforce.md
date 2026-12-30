# Suspicious data access by application in Salesforce

ID: analytics/suspicious-data-access-by-application-in-salesforce
Severity: Informational
Type: analytics
MITRE: Data from Information Repositories: Customer Relationship Management Software (T1213.004)
Tactics: Collection (TA0009)
Data sources: Salesforce
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce

A user accessed an abnormal amount of data via an application in Salesforce.

## Goal

Adversaries may leverage Customer Relationship Management (CRM) software to mine valuable information.

## Response

Identify the Application ID and the associated user context under which it is running. Analyze the objects and data accessed by the application. Determine if the volume of data exceeds the application's established baseline or business purpose. Validate the source IP address of the API calls and ensurethe requests originated from a trusted address. Review recent 'OAuth' permission changes or Application consent for suspicious activity.

## Variation 1: Suspicious data access by application in Salesforce with risky characteristics

Name: Suspicious data access by application in Salesforce with risky characteristics
Severity: Low
Description: A user accessed an abnormal amount of data via an application in Salesforce. The operation was done with risky parameters.

## Variation 2: Suspicious data access by application in Salesforce by Agentforce with risky characteristics

Name: Suspicious data access by application in Salesforce by Agentforce with risky characteristics
Severity: Low
Description: A user accessed an abnormal amount of data via an application in Salesforce. The operation was done with risky parameters.
