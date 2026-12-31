# Cloud infrastructure enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Infrastructure Discovery (T1580); Cloud Service Discovery (T1526)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-infrastructure-enumeration-activity

## Description

A cloud identity attempted to discover available resources within the cloud environment. This may indicate an adversary attempting to map the organization's cloud environment and discover cloud resources that may assist to perform additional attacks within the environment.

## Attacker's goals

Map the cloud environment and detect potential resources to abuse.

## Investigative actions

Check the identity's role designation in the organization. Identify which available resources were discovered. Investigate if the discovered resources were used to extract sensitive information or perform other attacks in the cloud environment.

## Variations (fields that differ from the rule above)

### Suspicious cloud infrastructure enumeration activity
Sev: Low
