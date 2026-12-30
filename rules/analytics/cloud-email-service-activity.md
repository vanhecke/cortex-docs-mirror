# Cloud email service activity

ID: analytics/cloud-email-service-activity
Severity: Low
Type: analytics_bioc
MITRE: Internal Spearphishing (T1534)
Tactics: Lateral Movement (TA0008)
Data sources: AWS Audit Log, Azure Audit Log
Modules: Cloud

A cloud Identity performed an email service operation.

## Goal

Abuse the cloud email service for sending phishing emails.

## Response

Check for any following actions related to this activity. Verify that the identity did not abuse the email service to send phishing emails to victims.

## Variation 1: Unusual cloud email service activity

Name: Unusual cloud email service activity
Description: A cloud Identity performed an email service operation for the first time in the tenant.

## Variation 2: Cloud email service entity creation

Name: Cloud email service entity creation
Description: A cloud Identity created a new cloud email identity.
