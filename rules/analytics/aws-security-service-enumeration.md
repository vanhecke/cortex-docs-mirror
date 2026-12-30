# AWS Security Service Enumeration

ID: analytics/aws-security-service-enumeration
Severity: Informational
Type: analytics
MITRE: Software Discovery (T1518), Software Discovery: Security Software Discovery (T1518.001), Cloud Infrastructure Discovery (T1580)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log
Modules: Cloud

AWS security service enumeration activity, potentially indicating reconnaissance.

## Goal

Reconnaissance of security defenses to assess and identify exploitable weaknesses.

## Response

Review which API calls were executed and their frequency. Analyze the identity performing the actions. Inspect configurations of enumerated services.

## Variation 1: AWS Multiple Security Services Enumeration

Name: AWS Multiple Security Services Enumeration
