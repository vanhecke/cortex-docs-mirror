# AWS Lambda infrastructure enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-lambda-infrastructure-enumeration-activity

## Description

Lambda infrastructure enumeration activity detected within a specific AWS region.

## Attacker's goals

Discover deployed functions and their configurations. Assess IAM policies, event triggers, and execution limits to evaluate privilege levels and potential abuse paths. Enumerate metadata for potential weaknesses or sensitive data.

## Investigative actions

Identify and review the specific Lambda enumeration API calls executed and their frequency. Verify the identity performing the calls and assess if this behavior is typical or anomalous. Correlate with other discovery activities and check related logs for suspicious patterns or subsequent actions.
