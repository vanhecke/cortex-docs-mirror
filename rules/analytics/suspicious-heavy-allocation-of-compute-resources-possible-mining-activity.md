# Suspicious heavy allocation of compute resources - possible mining activity
Sev: Medium
Tactic: Impact (TA0040); Initial Access (TA0001)
Tech: Resource Hijacking (T1496); Valid Accounts (T1078)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-heavy-allocation-of-compute-resources-possible-mining-activity

## Description

An identity allocated an unusual heavy compute resource, suspected as mining activity. Heavy machines normally have a high amount of CPU cores or attached with GPU, which are targeted by adversaries to mine Cryptocurrency.

## Attacker's goals

Leverage cloud compute resources to earn virtual currency.

## Investigative actions

Check the identity created resources and its legitimacy. Look for any unusual behavior originated from the suspected identity, and check if they're compromised, e.g. access key, service account, etc.

## Variations (fields that differ from the rule above)

### Suspicious heavy allocation of compute resources - possible mining activity
Sev: Low

### Suspicious heavy allocation of compute resources - possible mining activity
Sev: High

### Suspicious heavy allocation of compute resources - possible mining activity
