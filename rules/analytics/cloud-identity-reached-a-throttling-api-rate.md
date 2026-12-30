# Cloud identity reached a throttling API rate

ID: analytics/cloud-identity-reached-a-throttling-api-rate
Severity: Informational
Type: analytics_bioc
MITRE: Network Denial of Service (T1498)
Tactics: Impact (TA0040)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud

A cloud identity has executed a high volume of API calls, causing a throttling error.

## Goal

Abuse cloud resource, such behavior is usually seen during cryptocurrency attacks.

## Response

Check the identity created resources and their legitimacy. Look for any unusual behavior originated from the suspected identity.

## Variation 1: Cloud identity reached a highly unusual throttling API rate

Name: Cloud identity reached a highly unusual throttling API rate
Severity: Low
Description: A cloud identity has executed a high volume of API calls, causing a throttling error. This indicates on a high volume of cloud instances allocation, such activity may be related to a cryptocurrency attack.

## Variation 2: Cloud identity reached an unusual throttling API rate in the cloud project

Name: Cloud identity reached an unusual throttling API rate in the cloud project
Description: A cloud identity has executed a high volume of API calls, causing a throttling error. This API rate is unusual on the project level.

## Variation 3: Cloud identity reached an unusual throttling API rate

Name: Cloud identity reached an unusual throttling API rate
Description: A cloud identity has executed a high volume of API calls, causing a throttling error. This activity is unusual for The cloud identity, and was not seen in the last 30 days.
