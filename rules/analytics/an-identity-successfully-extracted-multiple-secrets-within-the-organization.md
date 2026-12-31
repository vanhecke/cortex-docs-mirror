# An identity successfully extracted multiple secrets within the organization
Sev: Low
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-identity-successfully-extracted-multiple-secrets-within-the-organization

## Description

An identity successfully dumped multiple secrets from the project. This may indicate an attacker's attempt to dump sensitive information from the cloud environment.

## Attacker's goals

Collect secrets from the cloud environment.

## Investigative actions

Check the accessed secrets' designation. Verify that the identity did not dump any sensitive information that it shouldn't.

## Variations (fields that differ from the rule above)

### An identity successfully enumerated and extracted multiple secrets within the organization
Sev: Medium

### An identity successfully extracted multiple secrets within the organization across multiple regions
Sev: Medium
