# An AWS EKS cluster was created or deleted
Sev: Informational
Tactic: Initial Access (TA0001); Impact (TA0040)
Tech: Data Destruction (T1485); Valid Accounts (T1078)
ReqData: AWS Audit Log
DetMods: Cloud
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/an-aws-eks-cluster-was-created-or-deleted

## Description

An AWS EKS cluster has been created or deleted.

## Attacker's goals

Gain access to the cluster and its resources. Gain access to sensitive data stored in the cluster.

## Investigative actions

Check whether the identity is authorized to perform changes to AWS EKS clusters.
