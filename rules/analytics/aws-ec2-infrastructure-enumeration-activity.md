# AWS EC2 infrastructure enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-ec2-infrastructure-enumeration-activity

## Description

EC2 infrastructure enumeration activity detected within a specific AWS region.

## Attacker's goals

Discover EC2 resources and network setup to find potential weaknesses or targets. Use the gathered information to enable lateral movement, privilege escalation, or data exfiltration.

## Investigative actions

Identify and review the specific EC2 enumeration API calls executed and their frequency. Verify the identity performing the calls and assess if this behavior is typical or anomalous. Correlate with other discovery activities and check related logs for suspicious patterns or subsequent actions.
