# Unusual secret management activity
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials (T1552); Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-secret-management-activity

## Description

A cloud Identity performed a secret management operation for the first time.

## Attacker's goals

Abuse exposed secrets to gain access to restricted cloud resources and applications.

## Investigative actions

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive secret management operation that it shouldn't.

## Variations (fields that differ from the rule above)

### Unusual secret management activity with anomalous indicators
Sev: Medium
