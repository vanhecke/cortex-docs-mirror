# Suspicious secrets dump activity
Sev: Informational
Tactic: Credential Access (TA0006); Collection (TA0009)
Tech: Unsecured Credentials (T1552); Data from Cloud Storage (T1530); Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-secrets-dump-activity

## Description

An identity dumped multiple secrets from the project, considerably more than usual. This may indicate an attacker's attempt to dump sensitive information from the cloud environment.

## Attacker's goals

Collect secrets from the cloud environment.

## Investigative actions

Check the accessed secrets' designation. Verify that the identity did not dump any sensitive information that it shouldn't.

## Variations (fields that differ from the rule above)

### An identity extracted every secret within the organization across multiple regions
Sev: Medium

### An identity extracted multiple secrets within the organization across multiple regions
Sev: Low
