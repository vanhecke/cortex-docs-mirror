# An IAM group was created
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Create Account (T1136)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-iam-group-was-created

## Description

An IAM group was created.

## Attacker's goals

Gain persistence through an IAM user who may be a member of the newly created group.

## Investigative actions

Review the group's permissions. Identify which users were added to the group.
