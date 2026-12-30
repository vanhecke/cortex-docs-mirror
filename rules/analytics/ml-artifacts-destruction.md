# ML artifacts destruction

ID: analytics/ml-artifacts-destruction
Severity: Low
Type: analytics
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud AI Infrastructure Analytics

An identity deleted multiple ML artifacts.

## Goal

Leverage access to the cloud to delete resources and cause damage to an organization's infrastructure.

## Response

Confirm the legitimacy of the suspected identity and what cloud resources have been deleted by the identity. Look for any unusual activity associated with the suspected identity and determine whether they are compromised.

## Variation 1: Unusual ML artifacts destruction

Name: Unusual ML artifacts destruction
Severity: Medium
Description: An identity deleted multiple ML artifacts. This large volume of deleted ML artifacts had not been seen across all projects for the last 30 days.
