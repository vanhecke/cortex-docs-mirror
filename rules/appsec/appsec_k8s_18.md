# Containers share host IPC namespace misconfiguration detected in code
RuleID: APPSEC_K8S_18
Sev: MEDIUM
Cat: Kubernetes
Subcat: Access Control
FW: Helm, Kubernetes, Kustomize, Terraform, Terraform Plan
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-k8s-18

## Impact

Pods share many resources, so it could make sense to share a process namespace. Some container images may expect to be isolated from other containers. Not sharing IPC namespaces helps ensure isolation. Containers in different pods have distinct IP addresses and will need special configuration to communicate by IPC.

## How to Fix

Resource: Pod / Deployment / DaemonSet / StatefulSet / ReplicaSet / ReplicationController / Job / CronJob Arguments: hostIPC (Optional) If true, the Pod uses the host's IPC namespace. Default to false. apiVersion: v1 kind: Pod metadata: name: <name> spec: + hostIPC: false # or do not include hostIPC --- apiVersion: batch/v1beta1 kind: CronJob metadata: name: <name> spec: schedule: <> jobTemplate: spec: template: spec: + hostIPC: false # or do not include hostIPC --- apiVersion: <> kind: <kind> metadata: name: <name> spec: template: spec: + hostIPC: false # or do not include hostIPC
