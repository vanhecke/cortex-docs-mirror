# A cloud function was created with an unusual runtime
Sev: Low
Tactic: Execution (TA0002)
Tech: Serverless Execution (T1648)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-cloud-function-was-created-with-an-unusual-runtime

## Description

A cloud function was created with an unusual runtime.

## Attacker's goals

Execute arbitrary code in cloud environments.

## Investigative actions

Examine the cloud function's code implementation and look for any unusual invocations. Check for any unusual activities within the same project.

## Variations (fields that differ from the rule above)

### A cloud function was created with an unusual runtime by a known cloud identity
Sev: Informational

### A cloud function was created with a runtime that was not seen in the organization

### A cloud function was created with a custom runtime
Sev: Medium
