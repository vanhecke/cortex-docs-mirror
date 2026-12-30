# seccomp profile is not set to Docker/Default or Runtime/Default misconfiguration detected in code

ID: appsec/appsec_k8s_32
Severity: Low
Tags: cortex-cloud, appsec

Secure computing mode (seccomp) is a Linux kernel feature used to restrict actions available within the container. The seccomp() system call operates on the seccomp state of the calling process. The default seccomp profile provides a reliable setting for running containers with seccomp and disables non-essential system calls.

## Response

Resource: Pod / Deployment / DaemonSet / StatefulSet / ReplicaSet / ReplicationController / Job / CronJob Arguments: metadata:annotations (Optional) Annotations attach arbitrary non-identifying metadata to objects. apiVersion: v1 kind: Pod metadata: name: <name> annotations: + seccomp.security.alpha.kubernetes.io/pod: "docker/default" or + seccomp.security.alpha.kubernetes.io/pod: "runtime/default" --- apiVersion: batch/v1beta1 kind: CronJob metadata: name: <name> spec: schedule: <> jobTemplate: spec: template: metadata: annotations: + seccomp.security.alpha.kubernetes.io/pod: "docker/default" or + seccomp.security.alpha.kubernetes.io/pod: "runtime/default" --- apiVersion: <> kind: <kind> metadata: name: <name> spec: template: metadata: annotations: + seccomp.security.alpha.kubernetes.io/pod: "docker/default" or + seccomp.security.alpha.kubernetes.io/pod: "runtime/default"
