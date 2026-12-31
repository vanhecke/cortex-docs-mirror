# AWS SSM parameters retrieval
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Credentials from Password Stores: Cloud Secrets Management Stores (T1555.006)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: SSM Remote Management Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-ssm-parameters-retrieval

## Description

An attempt was made to retrieve parameters stored in AWS SSM.

## Attacker's goals

Exfiltrate sensitive secrets stored in AWS SSM parameter store.

## Investigative actions

Investigate the purpose of the encrypted parameter and assess the sensitivity of its contents. Check if the access aligns with known workflows or automation, or if it indicates abnormal activity.

## Variations (fields that differ from the rule above)

### AWS SSM encrypted parameters retrieval

**Description:**
An attempt was made to retrieve encrypted parameters stored in AWS SSM.
