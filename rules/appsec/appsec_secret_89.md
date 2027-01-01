# Docker Swarm Join Token detected in code
RuleID: APPSEC_SECRET_89
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-89

## Impact

A Docker Swarm Join Token is a secret identifier used to authenticate and authorize a new node joining the cluster. Exposure allows an attacker to join an unauthorized node (manager or worker) to the cluster, potentially leading to cluster configuration breaches and unauthorized execution of workloads.

## How to Fix

[shared B0248]
