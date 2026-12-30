# Okta Reported Threat Detected

ID: analytics/okta-reported-threat-detected
Severity: Informational
Type: analytics
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: Okta Audit Log
Modules: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics

Okta Threat Insight Reported Threat Detected.

## Goal

An attacker tries infiltrating an Okta account to gain unauthorized access to valuable resources.

## Response

Investigate the original events that were reported as suspicious. Investigate additional alerts that are activated based on the IP address. Follow further actions done by the ip.

## Variation 1: Okta detected multiple threats from the same IP along with other suspicious characteristics

Name: Okta detected multiple threats from the same IP along with other suspicious characteristics
Severity: Low
