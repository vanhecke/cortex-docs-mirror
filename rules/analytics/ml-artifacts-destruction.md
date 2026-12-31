# ML artifacts destruction
Sev: Low
Tactic: Impact (TA0040)
Tech: Data Destruction (T1485)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud AI Infrastructure Analytics
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/ml-artifacts-destruction

## Description

An identity deleted multiple ML artifacts.

## Attacker's goals

Leverage access to the cloud to delete resources and cause damage to an organization's infrastructure.

## Investigative actions

Confirm the legitimacy of the suspected identity and what cloud resources have been deleted by the identity. Look for any unusual activity associated with the suspected identity and determine whether they are compromised.

## Variations (fields that differ from the rule above)

### Unusual ML artifacts destruction
Sev: Medium

**Description:**
An identity deleted multiple ML artifacts. This large volume of deleted ML artifacts had not been seen across all projects for the last 30 days.
