# Cloud compute instance user data script modification
Sev: Informational
Tactic: Execution (TA0002)
Tech: Cloud Administration Command (T1651)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/cloud-compute-instance-user-data-script-modification

## Description

The user data of a cloud compute instance was modified.

## Attacker's goals

Execute commands within virtual machines.

## Investigative actions

Verify whether this action is expected. Inspect the user data script for malicious content.

## Variations (fields that differ from the rule above)

### Unusual Cloud compute instance user data script modification
Sev: Low
