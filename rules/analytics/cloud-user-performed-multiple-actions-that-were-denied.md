# Cloud user performed multiple actions that were denied
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Account Discovery (T1087); Permission Groups Discovery (T1069)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: OCI Analytics
ActP: 14 Days
TestP: 10 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-user-performed-multiple-actions-that-were-denied

## Description

An identity performed multiple actions that were denied, which may indicate it is being misused.

## Attacker's goals

Execute various commands to explore the cloud environment.

## Investigative actions

Check if the API calls were made by the identity. Check if there are additional calls executed by the identity.

## Variations (fields that differ from the rule above)

### Cloud non-user identity performed multiple actions that were denied
Sev: Low
