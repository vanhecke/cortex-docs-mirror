# seccomp is not set to Docker/Default or Runtime/Default misconfiguration detected in code
RuleID: APPSEC_K8S_31
Sev: LOW
Cat: Kubernetes
Subcat: Access Control
FW: Helm, Kubernetes, Kustomize
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-k8s-31

## Impact

Secure computing mode (seccomp) is a Linux kernel feature used to restrict actions available within the container. The seccomp() system call operates on the seccomp state of the calling process. The default seccomp profile provides a reliable setting for running containers with seccomp and disables non-essential system calls.

## How to Fix

Resource: Pod / Deployment / DaemonSet / StatefulSet / ReplicaSet / ReplicationController / Job / CronJob Arguments: securityContext: seccompProfile: type: (Optional: Kubernetes > v1.19) Addition of seccompProfile type: RuntimeDefault or DockerDefault apiVersion: v1 kind: Pod metadata: name: <name> spec: containers: - name: <container name> image: <image> securityContext: + seccompProfile: + type: RuntimeDefault or + type: DockerDefault --- apiVersion: batch/v1beta1 kind: CronJob metadata: name: <name> spec: schedule: <> jobTemplate: spec: template: spec: securityContext: + seccompProfile: + type: RuntimeDefault or + type: DockerDefault --- apiVersion: <> kind: <kind> metadata: name: <name> spec: template: spec: securityContext: + seccompProfile: + type: RuntimeDefault or + type: DockerDefault
