# AWS Bedrock model invocation logging deletion

ID: analytics/aws-bedrock-model-invocation-logging-deletion
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools: Disable or Modify Cloud Log (T1685.002)
Tactics: Defense Impairment (TA0112)
Data sources: AWS Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

A cloud identity deleted the model invocation logging.

## Goal

Avoid detection by limiting collected data from models.

## Response

Investigate any unusual activity originating from the suspected identity.

## Variation 1: AWS Bedrock model invocation logging deletion by an identity with administrative activity

Name: AWS Bedrock model invocation logging deletion by an identity with administrative activity
Severity: Informational
Description: A cloud identity with administrative activity deleted the model invocation logging.

## Variation 2: AWS Bedrock model invocation logging was successfully deleted

Name: AWS Bedrock model invocation logging was successfully deleted
Description: A cloud identity successfully deleted the model invocation logging.
