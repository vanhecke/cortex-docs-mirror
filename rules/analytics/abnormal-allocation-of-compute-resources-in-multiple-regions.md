# Abnormal Allocation of compute resources in multiple regions
Sev: Informational
Tactic: Impact (TA0040); Initial Access (TA0001)
Tech: Resource Hijacking (T1496); Valid Accounts (T1078)
ReqData: AWS Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 30 Minutes
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/abnormal-allocation-of-compute-resources-in-multiple-regions

## Description

An identity allocated an unusual compute resource pool, suspected as mining activity.

## Attacker's goals

Leverage cloud compute resources to generate virtual currency.

## Investigative actions

Verify that the identity creating the resources is legitimate. Check for unusual behavior from this identity, including potential compromise (e.g., exposed access keys or service accounts).

## Variations (fields that differ from the rule above)

### Abnormal Unusual allocation of compute resources in multiple regions
Sev: High

### Abnormal Suspicious allocation of compute resources in multiple regions
Sev: High

### Abnormal Allocation of compute resources in a high number of regions
Sev: High

### Abnormal Allocation of compute resources in multiple regions by an unusual identity
Sev: Low
