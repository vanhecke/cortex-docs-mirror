# AWS Password Policy Discovery
Sev: Low
Tactic: Discovery (TA0007)
Tech: Password Policy Discovery (T1201)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-password-policy-discovery

## Description

A cloud identity has viewed the AWS account password policy.

## Attacker's goals

Obtaining the account password policy facilitates password brute-force attacks and enables lateral movement.

## Investigative actions

[shared B0247]
