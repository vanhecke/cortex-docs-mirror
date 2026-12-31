# A cloud identity performed multiple unusual activities
Sev: Medium
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-cloud-identity-performed-multiple-unusual-activities

## Description

A cloud identity performed multiple unusual activities across various cloud services.

## Attacker's goals

Adversaries may manipulate accounts to pivot to their next point in the environment, and eventually to access or manipulate data.

## Investigative actions

Check if the identity intended to preform this action or look for signs that the user account is compromised (e.g. abnormal logins, unusual activity).

## Variations (fields that differ from the rule above)

### A cloud identity performed multiple suspicious activities
Sev: Low
