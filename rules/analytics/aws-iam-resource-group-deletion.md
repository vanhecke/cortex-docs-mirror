# AWS IAM resource group deletion
Sev: Informational
Tactic: Impact (TA0040)
Tech: Account Access Removal (T1531)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/aws-iam-resource-group-deletion

## Description

An AWS IAM resource group was deleted, this action may affect the permissions of the members of the deleted group.

## Attacker's goals

An attacker may interrupt the availability of an account, this may revoke access to the account.

## Investigative actions

Check what members were affected by this action.
