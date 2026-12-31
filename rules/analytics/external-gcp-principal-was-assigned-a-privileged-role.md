# External GCP principal was assigned a privileged role
Sev: Medium
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation (T1098); Account Manipulation: Additional Cloud Roles (T1098.003)
ReqData: Gcp Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/external-gcp-principal-was-assigned-a-privileged-role

## Description

An external principal was assigned a privileged role on a GCP project.

## Attacker's goals

Maintain persistent access or escalate privileges within cloud environment.

## Investigative actions

Verify which permissions were granted to the external principal.
