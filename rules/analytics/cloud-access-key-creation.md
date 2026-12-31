# Cloud access key creation
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-access-key-creation

## Description

Cloud access key creation by a cloud identity.

## Attacker's goals

Persist in the environment.

## Investigative actions

investigate the identity who created the access keys. Check the access key activity in the organization.

## Variations (fields that differ from the rule above)

### Cloud access key creation with anomalous indicators
Sev: Medium

### Successful access key creation by an unusual identity type

### Unusual successful cloud access key creation
