# CPU limits are not set misconfiguration detected in code
RuleID: APPSEC_K8S_11
Sev: LOW
Cat: Kubernetes
Subcat: Resource Management
FW: Helm, Kubernetes, Kustomize, Terraform, Terraform Plan
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-k8s-11

## Impact

Kubernetes allows administrators to set CPU quotas in namespaces, as hard limits for resource usage. Containers cannot use more CPU than the configured limit. Provided the system has CPU time free, a container is guaranteed to be allocated as much CPU as it requests. CPU quotas are used to ensure adequate utilization of shared resources. A system without managed quotas could eventually collapse due to inadequate resources for the tasks it bares.

## How to Fix

Resource: Container Arguments: resources:limits:cpu (Optional) Defines the CPU limit for the container. apiVersion: v1 kind: Pod metadata: name: <name> spec: containers: - name: <container name> image: <image> resources: limits: + cpu: <cpu limit>
