# Kubernetes cluster credentials detected in code
RuleID: APPSEC_SECRET_200
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-200

## Impact

Kubernetes Cluster Credentials (e.g., tokens, kubeconfig) grant an attacker the ability to interact with the API server. Exposure leads to full control over the cluster's workload, allowing an attacker to deploy malicious containers, steal secrets (from K8s Secrets), or execute container escape attacks, posing a Critical Risk to the application environment.

## How to Fix

[shared B0248]
