# AWS Security Service Enumeration
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Software Discovery (T1518); Software Discovery: Security Software Discovery (T1518.001); Cloud Infrastructure Discovery (T1580)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 15 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-security-service-enumeration

## Description

AWS security service enumeration activity, potentially indicating reconnaissance.

## Attacker's goals

Reconnaissance of security defenses to assess and identify exploitable weaknesses.

## Investigative actions

Review which API calls were executed and their frequency. Analyze the identity performing the actions. Inspect configurations of enumerated services.

## Variations (fields that differ from the rule above)

### AWS Multiple Security Services Enumeration
