# AWS Bedrock model invocation logging deletion
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
ReqData: AWS Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/aws-bedrock-model-invocation-logging-deletion

## Description

A cloud identity deleted the model invocation logging.

## Attacker's goals

Avoid detection by limiting collected data from models.

## Investigative actions

[shared B0243]

## Variations (fields that differ from the rule above)

### AWS Bedrock model invocation logging deletion by an identity with administrative activity
Sev: Informational

**Description:**
A cloud identity with administrative activity deleted the model invocation logging.

### AWS Bedrock model invocation logging was successfully deleted

**Description:**
A cloud identity successfully deleted the model invocation logging.
