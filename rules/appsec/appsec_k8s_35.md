# Secrets used as environment variables misconfiguration detected in code
RuleID: APPSEC_K8S_35
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Helm, Kubernetes, Kustomize, Terraform, Terraform Plan
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-k8s-35

## Impact

Secrets can be mounted as data volumes or exposed as environment variables and used by a container in a pod to interact with external systems on your behalf. Secrets can also be used by other parts of the system, without being directly exposed to the pod. Benefits for storing secrets as files include: setting file permissions, projects of secret keys to specific paths, and consuming secret values from volumes.

## How to Fix

Resource: Container Arguments: env:valueFrom:secretKeyRef - uses a secret in an environment variable in a Pod envFrom:secretRef - defines all of the secret's data as the container environment variables apiVersion: v1 kind: Pod metadata: name: <pod name> spec: containers: - name: <container name> image: <image> env: - name: <env name> valueFrom: - secretKeyRef: - name: <secret key name> - key: <secret key> --- apiVersion: v1 kind: Pod metadata: name: <pod name> spec: containers: - name: <contianer name> image: <image> envFrom: - - secretRef: - name: <secret name>
