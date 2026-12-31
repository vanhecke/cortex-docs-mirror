# Multi region enumeration activity
Sev: Informational
Tactic: Discovery (TA0007); Stealth (TA0005)
Tech: Cloud Infrastructure Discovery (T1580); Unused/Unsupported Cloud Regions (T1535); Cloud Service Discovery (T1526)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 30 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/multi-region-enumeration-activity

## Description

An internal identity performed an operation on multiple regions, considerably more than usual. This may indicate an attacker's attempt to identify all available resources in the cloud environment.

## Attacker's goals

Discover cloud resources that are available within the environment and leverage them to perform additional attacks against the organization. Detect unused geographic regions and leverage them to evade detection of malicious operations.

## Investigative actions

Check the identity designation. Verify that the identity did not perform any operation in a region that it shouldn't.
