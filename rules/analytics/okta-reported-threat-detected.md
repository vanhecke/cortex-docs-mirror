# Okta Reported Threat Detected
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: Okta Audit Log
DetMods: Identity Threat Module, SaaS Threat Detection
Tags: Okta Audit Analytics
ActP: 14 Days
TestP: 3 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/okta-reported-threat-detected

## Description

Okta Threat Insight Reported Threat Detected.

## Attacker's goals

An attacker tries infiltrating an Okta account to gain unauthorized access to valuable resources.

## Investigative actions

Investigate the original events that were reported as suspicious. Investigate additional alerts that are activated based on the IP address. Follow further actions done by the ip.

## Variations (fields that differ from the rule above)

### Okta detected multiple threats from the same IP along with other suspicious characteristics
Sev: Low
