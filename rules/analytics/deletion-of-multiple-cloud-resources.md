# Deletion of multiple cloud resources

ID: analytics/deletion-of-multiple-cloud-resources
Severity: Informational
Type: analytics
MITRE: Data Destruction (T1485)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: OCI Analytics

An identity deleted multiple cloud resources.

## Goal

Leverage access to the cloud to delete resources and cause damage to an organization's infrastructure.

## Response

Confirm the legitimacy of the suspected identity and what cloud resources have been deleted by the identity. Look for any unusual activity associated with the suspected identity and determine whether they are compromised.

## Variation 1: Deletion of multiple cloud resources

Severity: Medium
Description: An identity deleted multiple cloud resources. This large volume of deleted cloud resources had not been seen across all projects for the last 30 days.

## Variation 2: Deletion of multiple cloud resources

Severity: Low
Description: An identity deleted multiple cloud resources. This large volume of deleted cloud resources had not been seen in this project for the last 30 days.
