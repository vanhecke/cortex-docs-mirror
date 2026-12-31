# Kubernetes enumeration activity
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Container and Resource Discovery (T1613); Cloud Service Discovery (T1526)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log; Kubernetes Audit Logs
DetMods: Cloud
Tags: Kubernetes - API
ActP: 14 Days
TestP: 10 Minutes
DedupP: 7 Days
src: analytics-alerts/alerts-by-name/kubernetes-enumeration-activity

## Description

An identity attempted to discover available resources within a cluster. This may indicate an adversary attempting to map the Kubernetes environment and discover resources that may assist to perform additional attacks within the environment.

## Attacker's goals

Map the cluster environment and detect potential resources to abuse.

## Investigative actions

Check the identity's role designation in the organization. Identify which available resources were discovered. Investigate if the discovered resources were used to extract sensitive information or perform other attacks in the cloud environment.

## Variations (fields that differ from the rule above)

### Suspicious Kubernetes enumeration activity
