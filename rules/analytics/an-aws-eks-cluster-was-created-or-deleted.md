# An AWS EKS cluster was created or deleted

ID: analytics/an-aws-eks-cluster-was-created-or-deleted
Severity: Informational
Type: analytics_bioc
MITRE: Data Destruction (T1485), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Impact (TA0040)
Data sources: AWS Audit Log
Modules: Cloud

An AWS EKS cluster has been created or deleted.

## Goal

Gain access to the cluster and its resources. Gain access to sensitive data stored in the cluster.

## Response

Check whether the identity is authorized to perform changes to AWS EKS clusters.
