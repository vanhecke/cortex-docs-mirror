# Rapid creation of multiple cloud identities
Sev: Low
Tactic: Persistence (TA0003)
Tech: Account Manipulation: Additional Cloud Credentials (T1098.001)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rapid-creation-of-multiple-cloud-identities

## Description

A cloud identity created an unusual number of cloud identities in a short period of time.

## Attacker's goals

Establish persistence by creating attacker-controlled service accounts.

## Investigative actions

Review the target service accounts and confirm they were expected. Compare the successful and total attempt counts -- a large gap indicates permission-denied enumeration. Investigate the acting identity for signs of compromise (e.g. leaked access key, unusual source ASN/geo). Check for related activity from the identity in the past 24h (role grants, access-key creation, console logins).

## Variations (fields that differ from the rule above)

### Rapid creation of multiple cloud identities in an established project with no prior identity creation in the past 30 days
Sev: Medium

**Description:**
A burst of cloud identity creations was observed in an established project (observed for at least 7 days) in which no successful cloud identity creation occurred in the past 30 days.
