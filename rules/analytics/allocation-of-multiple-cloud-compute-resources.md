# Allocation of multiple cloud compute resources
Sev: Informational
Tactic: Impact (TA0040); Initial Access (TA0001)
Tech: Resource Hijacking (T1496); Valid Accounts (T1078)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/allocation-of-multiple-cloud-compute-resources

## Description

An identity allocated multiple compute resources.

## Attacker's goals

Leverage cloud compute resources to earn virtual currency.

## Investigative actions

Check the identity created resources and its legitimacy. Look for any unusual behavior originated from the suspected identity, and check if they're compromised, e.g. Access key, service account, etc.

## Variations (fields that differ from the rule above)

### Unusual allocation of multiple cloud compute resources
Sev: High

**Description:**
An identity allocated multiple compute resources. This activity is highly unusual, such volume of compute allocation was not seen across all the projects during the past 30 days.

### Unusual allocation of multiple cloud compute resources
Sev: Medium

**Description:**
An identity allocated multiple compute resources. This activity is highly unusual, such volume of compute allocation was not seen at in this project during the past 30 days.

### Unusual allocation of multiple cloud compute resources
Sev: Medium

**Description:**
An identity allocated multiple compute resources. The allocated instances contains GPU accelerators, such pattern is related to a crypto mining activity.

### Allocation of multiple cloud compute resources with accelerator gear
Sev: Low

**Description:**
An identity allocated multiple compute resources. his activity is unusual for this identity in past 30 days.

### Unusual allocation attempt of multiple cloud compute resources
Sev: Low

**Description:**
An identity attempted to allocate multiple compute resources. This activity is highly unusual, such volume of compute allocation was not seen at in this project during the past 30 days.
