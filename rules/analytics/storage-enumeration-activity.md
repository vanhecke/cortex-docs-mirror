# Storage enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Cloud Storage Object Discovery (T1619); Cloud Infrastructure Discovery (T1580)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Stealth Tactics, Data Detection & Response
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/storage-enumeration-activity

## Description

An identity attempted to discover cloud objects within storage buckets. This might be an attempt by an adversary to find sensitive data stored in cloud storage, which could lead to data theft.

## Attacker's goals

Access sensitive data stored in cloud infrastructure.

## Investigative actions

Check the identity's role designation in the organization. Identify which storage buckets were enumerated and whether they contained sensitive information.
