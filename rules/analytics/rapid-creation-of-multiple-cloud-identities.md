# Rapid creation of multiple cloud identities

ID: analytics/rapid-creation-of-multiple-cloud-identities
Severity: Low
Type: analytics
MITRE: Account Manipulation: Additional Cloud Credentials (T1098.001)
Tactics: Persistence (TA0003)
Data sources: Gcp Audit Log
Modules: Cloud

A cloud identity created an unusual number of cloud identities in a short period of time.

## Goal

Establish persistence by creating attacker-controlled service accounts.

## Response

Review the target service accounts and confirm they were expected. Compare the successful and total attempt counts -- a large gap indicates permission-denied enumeration. Investigate the acting identity for signs of compromise (e.g. leaked access key, unusual source ASN/geo). Check for related activity from the identity in the past 24h (role grants, access-key creation, console logins).

## Variation 1: Rapid creation of multiple cloud identities in an established project with no prior identity creation in the past 30 days

Name: Rapid creation of multiple cloud identities in an established project with no prior identity creation in the past 30 days
Severity: Medium
Description: A burst of cloud identity creations was observed in an established project (observed for at least 7 days) in which no successful cloud identity creation occurred in the past 30 days.
