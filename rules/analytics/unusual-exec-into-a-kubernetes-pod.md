# Unusual exec into a Kubernetes Pod
Sev: Informational
Tactic: Execution (TA0002)
Tech: Container Administration Command (T1609)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/unusual-exec-into-a-kubernetes-pod

## Description

An identity initiated a shell session within a Kubernetes pod using the exec command. The command allows an identity to establish a temporary shell session and execute commands in the pod. This may indicate an attacker attempting to gain an interactive shell, which will allow access to the pod's data.

## Attacker's goals

Execute commands within the Kubernetes Pod. Access any resource the Kubernetes Pod has access to.

## Investigative actions

Check the identity's role designation in the organization. Inspect for any additional suspicious activities inside the Kubernetes Pod.

## Variations (fields that differ from the rule above)

### Failed exec attempt into a Kubernetes Pod

### First time execution into Kubernetes Pod at the cluster-level
Sev: Medium

### Identity executed into Kubernetes Pod for the first time
Sev: Low

### Identity executed into a Kubernetes namespace for the first time
Sev: Low

### Identity executed into a Kubernetes Pod for the first time
Sev: Low
