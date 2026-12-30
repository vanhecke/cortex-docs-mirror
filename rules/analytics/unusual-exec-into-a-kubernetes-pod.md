# Unusual exec into a Kubernetes Pod

ID: analytics/unusual-exec-into-a-kubernetes-pod
Severity: Informational
Type: analytics_bioc
MITRE: Container Administration Command (T1609)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

An identity initiated a shell session within a Kubernetes pod using the exec command. The command allows an identity to establish a temporary shell session and execute commands in the pod. This may indicate an attacker attempting to gain an interactive shell, which will allow access to the pod's data.

## Goal

Execute commands within the Kubernetes Pod. Access any resource the Kubernetes Pod has access to.

## Response

Check the identity's role designation in the organization. Inspect for any additional suspicious activities inside the Kubernetes Pod.

## Variation 1: Failed exec attempt into a Kubernetes Pod

Name: Failed exec attempt into a Kubernetes Pod

## Variation 2: First time execution into Kubernetes Pod at the cluster-level

Name: First time execution into Kubernetes Pod at the cluster-level
Severity: Medium

## Variation 3: Identity executed into Kubernetes Pod for the first time

Name: Identity executed into Kubernetes Pod for the first time
Severity: Low

## Variation 4: Identity executed into a Kubernetes namespace for the first time

Name: Identity executed into a Kubernetes namespace for the first time
Severity: Low

## Variation 5: Identity executed into a Kubernetes Pod for the first time

Name: Identity executed into a Kubernetes Pod for the first time
Severity: Low
