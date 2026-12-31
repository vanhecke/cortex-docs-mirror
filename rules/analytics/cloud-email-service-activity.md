# Cloud email service activity
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Internal Spearphishing (T1534)
ReqData: AWS Audit Log; Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-email-service-activity

## Description

A cloud Identity performed an email service operation.

## Attacker's goals

Abuse the cloud email service for sending phishing emails.

## Investigative actions

Check for any following actions related to this activity. Verify that the identity did not abuse the email service to send phishing emails to victims.

## Variations (fields that differ from the rule above)

### Unusual cloud email service activity

**Description:**
A cloud Identity performed an email service operation for the first time in the tenant.

### Cloud email service entity creation

**Description:**
A cloud Identity created a new cloud email identity.
