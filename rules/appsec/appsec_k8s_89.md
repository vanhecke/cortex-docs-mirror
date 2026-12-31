# The --secure-port argument is set to 0 misconfiguration detected in code
RuleID: APPSEC_K8S_89
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Helm, Kubernetes, Kustomize
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-k8s-89

## Impact

Do not disable the secure port. The secure port is used to serve https with authentication and authorization. If you disable it, no https traffic is served and all traffic is served unencrypted.

## How to Fix

Kind: Pod { "apiVersion: v1 kind: Pod metadata: creationTimestamp: null labels: component: kube-apiserver tier: control-plane name: kube-apiserver namespace: kube-system spec: containers: - command: + - kube-apiserver + - --secure-port=80 image: gcr.io/google_containers/kube-apiserver-amd64:v1.6.0 ...", }
