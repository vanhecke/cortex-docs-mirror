# Unusual AWS Bedrock model access request
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Cloud Accounts (T1078.004)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-aws-bedrock-model-access-request

## Description

A cloud identity requested access to an AWS Bedrock model. MITRE ATLAS Technique: AML.T0012 - Valid Accounts.

## Attacker's goals

Gain access to cloud AI/ML resources and services.

## Investigative actions

Examine which AWS Bedrock models were affected. Investigate any unusual activity originating from the suspected identity.
