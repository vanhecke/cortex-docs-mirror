# Anomaly event was raised in Salesforce
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: Salesforce
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Salesforce
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/anomaly-event-was-raised-in-salesforce

## Description

The application raised an anomaly event for a user. The application has built-in behavioral anomaly detection capabilities that flag unusual user activity or other anomalous patterns.

## Attacker's goals

Adversaries may trigger anomaly events in SaaS applications by performing actions that deviate from the compromised user's established behavior patterns, such as accessing the service from an unusual location, user agent, or IP address.

## Investigative actions

Review the anomaly details to understand what triggered the detection. To see the contributing factors for the anomaly look at the field 'SecurityEventData'. Correlate with sign-in events to verify the identity of the user. Check for other suspicious activities from the same user around the same time.

## Variations (fields that differ from the rule above)

### Anomaly event was raised in Salesforce with suspicious characteristics
Sev: Medium
