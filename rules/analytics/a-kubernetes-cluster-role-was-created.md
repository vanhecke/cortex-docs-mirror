# A Kubernetes cluster role was created
Sev: Informational
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Account Manipulation: Additional Container Cluster Roles (T1098.006)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-kubernetes-cluster-role-was-created

## Description

A Kubernetes cluster role was created.

## Attacker's goals

Create overpermissive cluster roles to escalate privileges within the Kubernetes cluster.

## Investigative actions

Check the permissions granted to the newly created Kubernetes cluster role. Check whether this cluster role was bound to an identity via a ClusterRoleBinding or RoleBinding. Verify whether the identity that created the cluster role is authorized to perform RBAC operations. Review subsequent API calls made by the same identity for signs of privilege escalation or lateral movement.

## Variations (fields that differ from the rule above)

### Administrative Kubernetes cluster role was created for the first time
Sev: Medium

**Description:**
A Kubernetes cluster role with administrative permissions was created for the first time by the identity.

### A Kubernetes cluster role with administrative permissions was created
Sev: Low

**Description:**
A Kubernetes cluster role with administrative permissions was created.

### A Kubernetes cluster role was created for the first time by the identity
Sev: Low

**Description:**
A Kubernetes cluster role was created for the first time by the identity.
