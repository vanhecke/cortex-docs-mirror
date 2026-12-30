# Kubernetes enumeration activity

ID: analytics/kubernetes-enumeration-activity
Severity: Informational
Type: analytics
MITRE: Container and Resource Discovery (T1613), Cloud Service Discovery (T1526)
Tactics: Discovery (TA0007)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log, Kubernetes Audit Logs
Modules: Cloud
Tags: Kubernetes - API

An identity attempted to discover available resources within a cluster. This may indicate an adversary attempting to map the Kubernetes environment and discover resources that may assist to perform additional attacks within the environment.

## Goal

Map the cluster environment and detect potential resources to abuse.

## Response

Check the identity's role designation in the organization. Identify which available resources were discovered. Investigate if the discovered resources were used to extract sensitive information or perform other attacks in the cloud environment.

## Variation 1: Suspicious Kubernetes enumeration activity

Name: Suspicious Kubernetes enumeration activity
