# Kubernetes pod creation from unknown container image registry

ID: analytics/kubernetes-pod-creation-from-unknown-container-image-registry
Severity: Low
Type: analytics_bioc
MITRE: Deploy Container (T1610)
Tactics: Execution (TA0002)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes pod was created with a container image from an unknown registry.

## Goal

Deploy container with a malicious image to facilitate execution.

## Response

Check the image registry designation in the organization. Scan the container image for any malicious components.

## Variation 1: Kubernetes pod creation from unusual container image registry

Name: Kubernetes pod creation from unusual container image registry
