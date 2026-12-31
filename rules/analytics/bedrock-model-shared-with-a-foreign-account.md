# Bedrock model shared with a foreign account
Sev: Low
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/bedrock-model-shared-with-a-foreign-account

## Description

A bedrock model was shared with a foreign account through AWS resource access manager.

## Attacker's goals

Exfiltrate the proprietary model to a foreign account and establish persistent access to it.

## Investigative actions

Investigate the foreign cloud accounts that gained access to the models. Assess the sensitivity of the shared models to determine the potential impact of this exposure. Identify the actor and investigate their identity for compromise.
