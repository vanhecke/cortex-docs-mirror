# A Kubernetes cluster role was created

ID: analytics/a-kubernetes-cluster-role-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: Additional Container Cluster Roles (T1098.006)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes cluster role was created.

## Goal

Create overpermissive cluster roles to escalate privileges within the Kubernetes cluster.

## Response

Check the permissions granted to the newly created Kubernetes cluster role. Check whether this cluster role was bound to an identity via a ClusterRoleBinding or RoleBinding. Verify whether the identity that created the cluster role is authorized to perform RBAC operations. Review subsequent API calls made by the same identity for signs of privilege escalation or lateral movement.

## Variation 1: Administrative Kubernetes cluster role was created for the first time

Name: Administrative Kubernetes cluster role was created for the first time
Severity: Medium
Description: A Kubernetes cluster role with administrative permissions was created for the first time by the identity.

## Variation 2: A Kubernetes cluster role with administrative permissions was created

Name: A Kubernetes cluster role with administrative permissions was created
Severity: Low
Description: A Kubernetes cluster role with administrative permissions was created.

## Variation 3: A Kubernetes cluster role was created for the first time by the identity

Name: A Kubernetes cluster role was created for the first time by the identity
Severity: Low
Description: A Kubernetes cluster role was created for the first time by the identity.
