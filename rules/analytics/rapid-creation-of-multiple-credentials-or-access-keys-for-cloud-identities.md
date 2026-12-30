# Rapid creation of multiple credentials or access keys for cloud identities

ID: analytics/rapid-creation-of-multiple-credentials-or-access-keys-for-cloud-identities
Severity: Low
Type: analytics
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: Gcp Audit Log
Modules: Cloud

A cloud identity created an unusual number of credentials or access keys in a short period of time.

## Goal

Establish persistence or escalate access by minting additional credentials for existing cloud identities.

## Response

Review the target service accounts and confirm new keys were expected. Compare the successful and total attempt counts -- a large gap indicates permission-denied enumeration. Investigate the acting identity for signs of compromise (e.g. leaked access key, unusual source ASN/geo). Check whether the new keys were subsequently used (authentication events from the affected SAs).

## Variation 1: Rapid creation of multiple cloud credentials in an established project with no prior credential creation in 30 days

Name: Rapid creation of multiple cloud credentials in an established project with no prior credential creation in 30 days
Severity: Medium
Description: A burst of cloud credential or access key creations was observed in an established project (observed for at least 7 days) in which no successful credential or access key creation occurred in the past 30 days.
