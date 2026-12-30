# Cloud infrastructure enumeration activity

ID: analytics/cloud-infrastructure-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Infrastructure Discovery (T1580), Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

A cloud identity attempted to discover available resources within the cloud environment. This may indicate an adversary attempting to map the organization's cloud environment and discover cloud resources that may assist to perform additional attacks within the environment.

## Goal

Map the cloud environment and detect potential resources to abuse.

## Response

Check the identity's role designation in the organization. Identify which available resources were discovered. Investigate if the discovered resources were used to extract sensitive information or perform other attacks in the cloud environment.

## Variation 1: Suspicious cloud infrastructure enumeration activity

Name: Suspicious cloud infrastructure enumeration activity
Severity: Low
