# Kubernetes pod creation from unknown container image registry
Sev: Low
Tactic: Execution (TA0002)
Tech: Deploy Container (T1610)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/kubernetes-pod-creation-from-unknown-container-image-registry

## Description

A Kubernetes pod was created with a container image from an unknown registry.

## Attacker's goals

Deploy container with a malicious image to facilitate execution.

## Investigative actions

Check the image registry designation in the organization. Scan the container image for any malicious components.

## Variations (fields that differ from the rule above)

### Kubernetes pod creation from unusual container image registry
