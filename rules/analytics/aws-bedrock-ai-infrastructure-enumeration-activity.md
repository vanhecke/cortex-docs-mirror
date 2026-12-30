# AWS Bedrock AI infrastructure enumeration activity

ID: analytics/aws-bedrock-ai-infrastructure-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

Bedrock AI infrastructure enumeration activity detected, potentially indicating reconnaissance on AI resources.

## Goal

Discover deployed AI agents, knowledge bases, and foundation models. Assess AI model configurations, inference profiles, and provisioned throughputs to evaluate potential abuse paths. Enumerate AI infrastructure metadata for potential weaknesses or sensitive data. MITRE ATLAS Technique: AML.T0007 - Discover ML Artifacts.

## Response

Identify and review the specific Bedrock enumeration API calls executed and their frequency. Verify the identity performing the calls and assess if this behavior is typical or anomalous. Correlate with other discovery activities and check related logs for suspicious patterns or subsequent actions.

## Variation 1: Suspicious AWS Bedrock AI infrastructure enumeration by an identity with no prior AI activity

Name: Suspicious AWS Bedrock AI infrastructure enumeration by an identity with no prior AI activity
