# Liveness probe is not configured misconfiguration detected in code
RuleID: APPSEC_K8S_8
Sev: LOW
Cat: Kubernetes
Subcat: Logging And Monitoring
FW: Helm, Kubernetes, Kustomize, Terraform, Terraform Plan
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-k8s-8

## Impact

The kubelet uses liveness probes to know when to schedule restarts for containers. Restarting a container in a deadlock state can help to make the application more available, despite bugs. If a container is unresponsive, either to a deadlocked application or a multi-threading defect, restarting the container can make the application more available, despite the defect.

## How to Fix

Resource: Container Field: livenessProbe (Optional) The probe describes a health check to be performed against a container to determine whether it is alive or not. Its arguments may include: exec, failureThreshold, httpGet, initialDelaySeconds, periodSeconds, successThreshold, tcpSocket and timeoutSeconds. apiVersion: v1 kind: Pod metadata: name: <name> spec: containers: - name: <container name> image: <image> + livenessProbe: <Probe arguments>
