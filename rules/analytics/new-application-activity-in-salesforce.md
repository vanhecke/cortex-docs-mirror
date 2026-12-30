# New application activity in Salesforce

ID: analytics/new-application-activity-in-salesforce
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: Salesforce
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce

An application that hasn't been seen in the past 30 days performed an action in Salesforce.

## Goal

Adversaries may register or authorize a new OAuth application to obtain persistent, delegated access to a compromised user's SaaS data without repeatedly using stolen credentials.

## Response

Verify whether the application is legitimate and was authorized for a business purpose. Review the permissions granted to the application. Correlate with sign-in events to verify the identity of the user who authorized the application. Check whether the same user recently authorized other rarely-seen applications.

## Variation 1: New application activity in Salesforce with suspicious characteristics

Name: New application activity in Salesforce with suspicious characteristics
Severity: Low
Description: An application that hasn't been seen in the past 30 days performed an action in Salesforce alongside other suspicious characteristics.
