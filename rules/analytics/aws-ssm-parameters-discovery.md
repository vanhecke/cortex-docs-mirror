# AWS SSM parameters discovery
Sev: Informational
Tactic: Credential Access (TA0006); Discovery (TA0007)
Tech: Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006); Cloud Service Discovery (T1526)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: SSM Remote Management Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-ssm-parameters-discovery

## Description

An attempt was made to list parameters stored in AWS SSM.

## Attacker's goals

Exfiltrate sensitive secrets stored in SSM parameter store.

## Investigative actions

Check if the secrets manager activity aligns with known workflows or automation, or if it indicates abnormal activity. Follow further actions done by the identity.

## Variations (fields that differ from the rule above)

### Unusual AWS SSM parameters discovery
