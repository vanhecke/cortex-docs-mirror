# A Kubernetes ephemeral container was created
Sev: Informational
Tactic: Execution (TA0002)
Tech: Deploy Container (T1610)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-ephemeral-container-was-created

## Description

A Kubernetes ephemeral container was created.

## Attacker's goals

Deploy a container into an environment to facilitate execution.

## Investigative actions

Check which changes were made to the Kubernetes deployment.
