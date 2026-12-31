# Unusual certificate management activity
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Private Keys (T1552.004)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-certificate-management-activity

## Description

A cloud identity performed a certificate management operation for the first time.

## Attacker's goals

Abuse certificate management functionalities to generate valid signed certificates, which enable to launch man-in-the-middle attacks against different services.

## Investigative actions

Check the identity's role designation in the organization. Verify that the identity did not perform any sensitive certificate management operation that it shouldn't.

## Variations (fields that differ from the rule above)

### Unusual certificate management activity with anomalous indicators
Sev: Medium
