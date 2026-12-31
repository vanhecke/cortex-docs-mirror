# The --read-only-port argument is not set to 0 misconfiguration detected in code
RuleID: APPSEC_K8S_141
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Helm, Kubernetes, Kustomize
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-k8s-141

## Impact

Disable the read-only port. The Kubelet process provides a read-only API in addition to the main Kubelet API. Unauthenticated access is provided to this read-only API which could possibly retrieve potentially sensitive information about the cluster.

## How to Fix

Kind: Pod { "apiVersion: v1 kind: Pod metadata: creationTimestamp: null labels: component: kubelet tier: control-plane name: kubelet namespace: kube-system spec: containers: - command: + - kubelet + - --read-only-port=0 image: gcr.io/google_containers/kubelet-amd64:v1.6.0 ...", }
