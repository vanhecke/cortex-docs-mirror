# The --cert-file and --key-file arguments are not set appropriately misconfiguration detected in code
RuleID: APPSEC_K8S_116
Sev: HIGH
Cat: Kubernetes
Subcat: Native Security Controls
FW: Helm, Kubernetes, Kustomize
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-k8s-116

## Impact

Configure TLS encryption for the etcd service. etcd is a highly-available key value store used by Kubernetes deployments for persistent storage of all of its REST API objects. These objects are sensitive in nature and should be encrypted in transit.

## How to Fix

Kind: Pod { "apiVersion: v1 kind: Pod metadata: creationTimestamp: null labels: component: kube-apiserver tier: control-plane name: kube-apiserver namespace: kube-system spec: containers: - command: + - kube-apiserver + - --etcd-certfile=/path/to/cert + - --etcd-keyfile=/path/to/key image: gcr.io/google_containers/kube-apiserver-amd64:v1.6.0", }
