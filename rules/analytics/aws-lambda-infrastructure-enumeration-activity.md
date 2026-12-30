# AWS Lambda infrastructure enumeration activity

ID: analytics/aws-lambda-infrastructure-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Infrastructure Discovery (T1580)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

Lambda infrastructure enumeration activity detected within a specific AWS region.

## Goal

Discover deployed functions and their configurations. Assess IAM policies, event triggers, and execution limits to evaluate privilege levels and potential abuse paths. Enumerate metadata for potential weaknesses or sensitive data.

## Response

Identify and review the specific Lambda enumeration API calls executed and their frequency. Verify the identity performing the calls and assess if this behavior is typical or anomalous. Correlate with other discovery activities and check related logs for suspicious patterns or subsequent actions.
