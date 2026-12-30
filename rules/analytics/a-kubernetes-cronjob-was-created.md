# A Kubernetes Cronjob was created

ID: analytics/a-kubernetes-cronjob-was-created
Severity: Informational
Type: analytics_bioc
MITRE: Scheduled Task/Job: Container Orchestration Job (T1053.007)
Tactics: Persistence (TA0003)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

A Kubernetes CronJob was created.

## Goal

Maintain persistence by scheduling deployment of containers configured to execute malicious code.

## Response

Check which changes were made to the Kubernetes CronJob.
