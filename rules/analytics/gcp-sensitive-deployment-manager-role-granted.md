# GCP sensitive Deployment Manager role granted
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/gcp-sensitive-deployment-manager-role-granted

## Description

A cloud identity granted itself a sensitive Deployment Manager IAM role.

## Attacker's goals

Maintain persistent access or escalate privileges within the cloud environment.

## Investigative actions

Verify which permissions were granted to the identity.

## Variations (fields that differ from the rule above)

### GCP sensitive Deployment Manager role granted
Sev: Medium
