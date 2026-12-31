# A Kubernetes Cronjob was created
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Scheduled Task/Job: Container Orchestration Job (T1053.007)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/a-kubernetes-cronjob-was-created

## Description

A Kubernetes CronJob was created.

## Attacker's goals

Maintain persistence by scheduling deployment of containers configured to execute malicious code.

## Investigative actions

Check which changes were made to the Kubernetes CronJob.
