# A cloud identity executed an API call from an unusual country

ID: analytics/a-cloud-identity-executed-an-api-call-from-an-unusual-country
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078)
Tactics: Initial Access (TA0001)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API, OCI Analytics

A cloud identity that normally connects from a limited set of countries connected from a new country for the first time.

## Goal

Access sensitive resources and gain high privileges.

## Response

Check if the identity routed their traffic via a VPN or shared their credentials with a remote employee.

## Variation 1: A suspicious cloud identity executed an API call from an unusual country

Name: A suspicious cloud identity executed an API call from an unusual country
Severity: Medium

## Variation 2: A Kubernetes identity executed an API call from a country that was not seen in the organization

Name: A Kubernetes identity executed an API call from a country that was not seen in the organization
Severity: Medium
Description: A Kubernetes identity that normally connects from a limited set of countries connected from a new country for the first time.

## Variation 3: A cloud identity executed an API call from a country that was not seen in the organization

Name: A cloud identity executed an API call from a country that was not seen in the organization
Severity: Medium

## Variation 4: A cloud identity executed an API call from an unusual country


## Variation 5: A Kubernetes API call was executed from an unusual country

Name: A Kubernetes API call was executed from an unusual country
Severity: Low
Description: A Kubernetes identity that normally connects from a limited set of countries connected from a new country for the first time.

## Variation 6: A cloud API call was executed from an unusual country

Name: A cloud API call was executed from an unusual country
Severity: Low

## Variation 7: A cloud identity executed an API call from an unusual country using a compromised AWS access key

Name: A cloud identity executed an API call from an unusual country using a compromised AWS access key
Severity: High
