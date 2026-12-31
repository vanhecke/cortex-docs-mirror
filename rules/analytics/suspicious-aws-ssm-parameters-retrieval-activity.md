# Suspicious AWS SSM parameters retrieval activity
Sev: Informational
Tactic: Credential Access (TA0006); Collection (TA0009)
Tech: Unsecured Credentials (T1552); Data from Cloud Storage (T1530)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: SSM Remote Management Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-aws-ssm-parameters-retrieval-activity

## Description

An identity dumped multiple AWS SSM parameters from the project. This may indicate an attacker's attempt to dump sensitive information from the cloud environment.

## Attacker's goals

Collect secrets from the cloud environment.

## Investigative actions

Check the accessed parameters' designation. Verify that the identity did not dump any sensitive information that it shouldn't.

## Variations (fields that differ from the rule above)

### A non admin identity extracted multiple secrets within the organization across multiple regions
Sev: Low
