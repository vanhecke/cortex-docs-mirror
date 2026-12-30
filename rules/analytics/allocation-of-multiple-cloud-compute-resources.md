# Allocation of multiple cloud compute resources

ID: analytics/allocation-of-multiple-cloud-compute-resources
Severity: Informational
Type: analytics
MITRE: Resource Hijacking (T1496), Valid Accounts (T1078)
Tactics: Impact (TA0040), Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

An identity allocated multiple compute resources.

## Goal

Leverage cloud compute resources to earn virtual currency.

## Response

Check the identity created resources and its legitimacy. Look for any unusual behavior originated from the suspected identity, and check if they're compromised, e.g. Access key, service account, etc.

## Variation 1: Unusual allocation of multiple cloud compute resources

Name: Unusual allocation of multiple cloud compute resources
Severity: High
Description: An identity allocated multiple compute resources. This activity is highly unusual, such volume of compute allocation was not seen across all the projects during the past 30 days.

## Variation 2: Unusual allocation of multiple cloud compute resources

Name: Unusual allocation of multiple cloud compute resources
Severity: Medium
Description: An identity allocated multiple compute resources. This activity is highly unusual, such volume of compute allocation was not seen at in this project during the past 30 days.

## Variation 3: Unusual allocation of multiple cloud compute resources

Name: Unusual allocation of multiple cloud compute resources
Severity: Medium
Description: An identity allocated multiple compute resources. The allocated instances contains GPU accelerators, such pattern is related to a crypto mining activity.

## Variation 4: Allocation of multiple cloud compute resources with accelerator gear

Name: Allocation of multiple cloud compute resources with accelerator gear
Severity: Low
Description: An identity allocated multiple compute resources. his activity is unusual for this identity in past 30 days.

## Variation 5: Unusual allocation attempt of multiple cloud compute resources

Name: Unusual allocation attempt of multiple cloud compute resources
Severity: Low
Description: An identity attempted to allocate multiple compute resources. This activity is highly unusual, such volume of compute allocation was not seen at in this project during the past 30 days.
