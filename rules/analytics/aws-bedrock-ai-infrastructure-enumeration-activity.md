# AWS Bedrock AI infrastructure enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Service Discovery (T1526)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-bedrock-ai-infrastructure-enumeration-activity

## Description

Bedrock AI infrastructure enumeration activity detected, potentially indicating reconnaissance on AI resources.

## Attacker's goals

Discover deployed AI agents, knowledge bases, and foundation models. Assess AI model configurations, inference profiles, and provisioned throughputs to evaluate potential abuse paths. Enumerate AI infrastructure metadata for potential weaknesses or sensitive data. MITRE ATLAS Technique: AML.T0007 - Discover ML Artifacts.

## Investigative actions

Identify and review the specific Bedrock enumeration API calls executed and their frequency. Verify the identity performing the calls and assess if this behavior is typical or anomalous. Correlate with other discovery activities and check related logs for suspicious patterns or subsequent actions.

## Variations (fields that differ from the rule above)

### Suspicious AWS Bedrock AI infrastructure enumeration by an identity with no prior AI activity
