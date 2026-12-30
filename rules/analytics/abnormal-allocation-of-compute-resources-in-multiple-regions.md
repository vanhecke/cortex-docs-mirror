# Abnormal Allocation of compute resources in multiple regions

ID: analytics/abnormal-allocation-of-compute-resources-in-multiple-regions
Severity: Informational
Type: analytics
MITRE: Resource Hijacking (T1496), Valid Accounts (T1078)
Tactics: Impact (TA0040), Initial Access (TA0001)
Data sources: AWS Audit Log, Gcp Audit Log
Modules: Cloud

An identity allocated an unusual compute resource pool, suspected as mining activity.

## Goal

Leverage cloud compute resources to generate virtual currency.

## Response

Verify that the identity creating the resources is legitimate. Check for unusual behavior from this identity, including potential compromise (e.g., exposed access keys or service accounts).

## Variation 1: Abnormal Unusual allocation of compute resources in multiple regions

Name: Abnormal Unusual allocation of compute resources in multiple regions
Severity: High

## Variation 2: Abnormal Suspicious allocation of compute resources in multiple regions

Name: Abnormal Suspicious allocation of compute resources in multiple regions
Severity: High

## Variation 3: Abnormal Allocation of compute resources in a high number of regions

Name: Abnormal Allocation of compute resources in a high number of regions
Severity: High

## Variation 4: Abnormal Allocation of compute resources in multiple regions by an unusual identity

Name: Abnormal Allocation of compute resources in multiple regions by an unusual identity
Severity: Low
