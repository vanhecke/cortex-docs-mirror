# Suspicious data access by application in Salesforce
Sev: Informational
Tactic: Collection (TA0009)
Tech: Data from Information Repositories: Customer Relationship Management Software (T1213.004)
ReqData: Salesforce
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-data-access-by-application-in-salesforce

## Description

A user accessed an abnormal amount of data via an application in Salesforce.

## Attacker's goals

Adversaries may leverage Customer Relationship Management (CRM) software to mine valuable information.

## Investigative actions

Identify the Application ID and the associated user context under which it is running. Analyze the objects and data accessed by the application. Determine if the volume of data exceeds the application's established baseline or business purpose. Validate the source IP address of the API calls and ensurethe requests originated from a trusted address. Review recent 'OAuth' permission changes or Application consent for suspicious activity.

## Variations (fields that differ from the rule above)

### Suspicious data access by application in Salesforce with risky characteristics
Sev: Low

**Description:**
A user accessed an abnormal amount of data via an application in Salesforce. The operation was done with risky parameters.

### Suspicious data access by application in Salesforce by Agentforce with risky characteristics
Sev: Low

**Description:**
A user accessed an abnormal amount of data via an application in Salesforce. The operation was done with risky parameters.
