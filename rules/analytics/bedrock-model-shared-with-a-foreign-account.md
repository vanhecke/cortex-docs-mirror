# Bedrock model shared with a foreign account

ID: analytics/bedrock-model-shared-with-a-foreign-account
Severity: Low
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A bedrock model was shared with a foreign account through AWS resource access manager.

## Goal

Exfiltrate the proprietary model to a foreign account and establish persistent access to it.

## Response

Investigate the foreign cloud accounts that gained access to the models. Assess the sensitivity of the shared models to determine the potential impact of this exposure. Identify the actor and investigate their identity for compromise.
