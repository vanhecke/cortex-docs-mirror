# Kubernetes admission controller activity

ID: analytics/kubernetes-admission-controller-activity
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Unsecured Credentials: Container API (T1552.007)
Tactics: Persistence (TA0003), Credential Access (TA0006)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes admission controller has been created or modified.

## Goal

Intercept the requests to the Kubernetes API sever, records secrets, and other sensitive information. Modify requests to the Kubernetes API sever.

## Response

Verify whether the identity should use Kubernetes admission controllers. Examine the role of the Kubernetes admission controller and its intended function. Investigate other operations that were performed by the identity within the cluster.

## Variation 1: Kubernetes validating admission controller was used in the organization for the first time

Name: Kubernetes validating admission controller was used in the organization for the first time
Severity: Low
Description: A validating Kubernetes admission controller has been created or modified.

## Variation 2: Kubernetes mutating admission controller was used in the organization for the first time

Name: Kubernetes mutating admission controller was used in the organization for the first time
Severity: Medium
Description: A mutating Kubernetes admission controller has been created or modified.

## Variation 3: Kubernetes validating admission controller was used in the cluster for the first time

Name: Kubernetes validating admission controller was used in the cluster for the first time
Severity: Low
Description: A validating Kubernetes admission controller has been created or modified.

## Variation 4: Kubernetes mutating admission controller was used in the cluster for the first time

Name: Kubernetes mutating admission controller was used in the cluster for the first time
Severity: Medium
Description: A mutating Kubernetes admission controller has been created or modified.
