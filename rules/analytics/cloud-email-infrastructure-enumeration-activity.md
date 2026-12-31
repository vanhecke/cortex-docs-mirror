# Cloud email infrastructure enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580); Cloud Service Discovery (T1526)
ReqData: AWS Audit Log; Azure Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 10 Minutes
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/cloud-email-infrastructure-enumeration-activity

## Description

A cloud identity attempted to discover available email sending resources within the cloud environment. This may indicate an adversary attempting to map the organization's email sending environment and discover cloud resources that may assist to send phishing emails or spam.

## Attacker's goals

Map the cloud email environment and detect potential email resources to abuse.

## Investigative actions

Check the identity's role designation in the organization. Identify which available email resources were discovered. Investigate if the discovered email resources were used to send phishing emails or spam, or perform other attacks in the cloud environment.
