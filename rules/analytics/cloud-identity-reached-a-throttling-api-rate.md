# Cloud identity reached a throttling API rate
Sev: Informational
Tactic: Impact (TA0040)
Tech: Network Denial of Service (T1498)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/cloud-identity-reached-a-throttling-api-rate

## Description

A cloud identity has executed a high volume of API calls, causing a throttling error.

## Attacker's goals

Abuse cloud resource, such behavior is usually seen during cryptocurrency attacks.

## Investigative actions

Check the identity created resources and their legitimacy. Look for any unusual behavior originated from the suspected identity.

## Variations (fields that differ from the rule above)

### Cloud identity reached a highly unusual throttling API rate
Sev: Low

**Description:**
A cloud identity has executed a high volume of API calls, causing a throttling error. This indicates on a high volume of cloud instances allocation, such activity may be related to a cryptocurrency attack.

### Cloud identity reached an unusual throttling API rate in the cloud project

**Description:**
A cloud identity has executed a high volume of API calls, causing a throttling error. This API rate is unusual on the project level.

### Cloud identity reached an unusual throttling API rate

**Description:**
A cloud identity has executed a high volume of API calls, causing a throttling error. This activity is unusual for The cloud identity, and was not seen in the last 30 days.
