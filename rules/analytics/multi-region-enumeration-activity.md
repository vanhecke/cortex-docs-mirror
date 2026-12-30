# Multi region enumeration activity

ID: analytics/multi-region-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Cloud Infrastructure Discovery (T1580), Unused/Unsupported Cloud Regions (T1535), Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007), Stealth (TA0005)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

An internal identity performed an operation on multiple regions, considerably more than usual. This may indicate an attacker's attempt to identify all available resources in the cloud environment.

## Goal

Discover cloud resources that are available within the environment and leverage them to perform additional attacks against the organization. Detect unused geographic regions and leverage them to evade detection of malicious operations.

## Response

Check the identity designation. Verify that the identity did not perform any operation in a region that it shouldn't.
