# The --authorization-mode argument is set to AlwaysAllow for Kubelet misconfiguration detected in cod

ID: appsec/appsec_k8s_74
Severity: Medium
Tags: cortex-cloud, appsec

Do not always authorize all requests. The API Server, can be configured to allow all requests. This mode should not be used on any production cluster.

## Response

Kind: Pod { "apiVersion: v1 kind: Pod metadata: creationTimestamp: null labels: component: kube-apiserver tier: control-plane name: kube-apiserver namespace: kube-system spec: containers: - command: + - kube-apiserver + - --authorization-mode=RBAC,node image: gcr.io/google_containers/kube-apiserver-amd64:v1.6.0 ...", }
