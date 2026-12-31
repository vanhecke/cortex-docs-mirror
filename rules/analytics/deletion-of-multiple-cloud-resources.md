# Deletion of multiple cloud resources
Sev: Informational
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: OCI Analytics
ActP: 14 Days
TestP: 30 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/deletion-of-multiple-cloud-resources

## Description

An identity deleted multiple cloud resources.

## Attacker's goals

Leverage access to the cloud to delete resources and cause damage to an organization's infrastructure.

## Investigative actions

Confirm the legitimacy of the suspected identity and what cloud resources have been deleted by the identity. Look for any unusual activity associated with the suspected identity and determine whether they are compromised.

## Variations (fields that differ from the rule above)

### Deletion of multiple cloud resources
Sev: Medium

**Description:**
An identity deleted multiple cloud resources. This large volume of deleted cloud resources had not been seen across all projects for the last 30 days.

### Deletion of multiple cloud resources
Sev: Low

**Description:**
An identity deleted multiple cloud resources. This large volume of deleted cloud resources had not been seen in this project for the last 30 days.
