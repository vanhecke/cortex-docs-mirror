# Anomaly event was raised in Salesforce

ID: analytics/anomaly-event-was-raised-in-salesforce
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Cloud Accounts (T1078.004)
Tactics: Initial Access (TA0001)
Data sources: Salesforce
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce

The application raised an anomaly event for a user. The application has built-in behavioral anomaly detection capabilities that flag unusual user activity or other anomalous patterns.

## Goal

Adversaries may trigger anomaly events in SaaS applications by performing actions that deviate from the compromised user's established behavior patterns, such as accessing the service from an unusual location, user agent, or IP address.

## Response

Review the anomaly details to understand what triggered the detection. To see the contributing factors for the anomaly look at the field 'SecurityEventData'. Correlate with sign-in events to verify the identity of the user. Check for other suspicious activities from the same user around the same time.

## Variation 1: Anomaly event was raised in Salesforce with suspicious characteristics

Name: Anomaly event was raised in Salesforce with suspicious characteristics
Severity: Medium
