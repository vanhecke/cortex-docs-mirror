# Kubernetes RBAC enumeration

ID: analytics/kubernetes-rbac-enumeration
Severity: Low
Type: analytics_bioc
MITRE: Permission Groups Discovery (T1069), Permission Groups Discovery: Cloud Groups (T1069.003)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

An identity read Kubernetes RBAC objects for the first time.

## Goal

Map the permissions granted in the cluster to plan privilege escalation or lateral movement. Identify over-permissive roles that can be bound to a controlled service account.

## Response

Check whether {identity_name} is expected to read RBAC roles and bindings. The event was originated from {caller_ip} using {user_agent} - verify the source is a known administrative tool. Review whether the identity subsequently created, patched or deleted any role or binding. Review other operations performed by the identity in the cluster around the same time.

## Variation 1: Kubernetes RBAC enumeration by an unfamiliar client that also modifies RBAC

Name: Kubernetes RBAC enumeration by an unfamiliar client that also modifies RBAC
Severity: Medium

## Variation 2: Kubernetes RBAC enumeration by an unfamiliar client

Name: Kubernetes RBAC enumeration by an unfamiliar client
