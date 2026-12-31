# Kubernetes RBAC enumeration
Sev: Low
Tactic: Discovery (TA0007)
Tech: Permission Groups Discovery (T1069); Permission Groups Discovery: Cloud Groups (T1069.003)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/kubernetes-rbac-enumeration

## Description

An identity read Kubernetes RBAC objects for the first time.

## Attacker's goals

Map the permissions granted in the cluster to plan privilege escalation or lateral movement. Identify over-permissive roles that can be bound to a controlled service account.

## Investigative actions

Check whether {identity_name} is expected to read RBAC roles and bindings. The event was originated from {caller_ip} using {user_agent} - verify the source is a known administrative tool. Review whether the identity subsequently created, patched or deleted any role or binding. Review other operations performed by the identity in the cluster around the same time.

## Variations (fields that differ from the rule above)

### Kubernetes RBAC enumeration by an unfamiliar client that also modifies RBAC
Sev: Medium

### Kubernetes RBAC enumeration by an unfamiliar client
