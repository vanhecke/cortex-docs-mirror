# A cloud function was created with an unusual runtime

ID: analytics/a-cloud-function-was-created-with-an-unusual-runtime
Severity: Low
Type: analytics_bioc
MITRE: Serverless Execution (T1648)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

A cloud function was created with an unusual runtime.

## Goal

Execute arbitrary code in cloud environments.

## Response

Examine the cloud function's code implementation and look for any unusual invocations. Check for any unusual activities within the same project.

## Variation 1: A cloud function was created with an unusual runtime by a known cloud identity

Name: A cloud function was created with an unusual runtime by a known cloud identity
Severity: Informational

## Variation 2: A cloud function was created with a runtime that was not seen in the organization

Name: A cloud function was created with a runtime that was not seen in the organization

## Variation 3: A cloud function was created with a custom runtime

Name: A cloud function was created with a custom runtime
Severity: Medium
