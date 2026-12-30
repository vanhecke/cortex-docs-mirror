# Suspicious heavy allocation of compute resources - possible mining activity

ID: analytics/suspicious-heavy-allocation-of-compute-resources-possible-mining-activity
Severity: Medium
Type: analytics_bioc
MITRE: Resource Hijacking (T1496), Valid Accounts (T1078)
Tactics: Impact (TA0040), Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

An identity allocated an unusual heavy compute resource, suspected as mining activity. Heavy machines normally have a high amount of CPU cores or attached with GPU, which are targeted by adversaries to mine Cryptocurrency.

## Goal

Leverage cloud compute resources to earn virtual currency.

## Response

Check the identity created resources and its legitimacy. Look for any unusual behavior originated from the suspected identity, and check if they're compromised, e.g. access key, service account, etc.

## Variation 1: Suspicious heavy allocation of compute resources - possible mining activity

Severity: Low

## Variation 2: Suspicious heavy allocation of compute resources - possible mining activity

Severity: High

## Variation 3: Suspicious heavy allocation of compute resources - possible mining activity
