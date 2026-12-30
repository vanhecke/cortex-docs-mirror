# The --insecure-bind-address argument is set misconfiguration detected in code

ID: appsec/appsec_k8s_86
Severity: High
Tags: cortex-cloud, appsec

Do not bind the insecure API service. If you bind the apiserver to an insecure address, basically anyone who could connect to it over the insecure port, would have unauthenticated and unencrypted access to your master node. The apiserver doesn't do any authentication checking for insecure binds and traffic to the Insecure API port is not encrpyted, allowing attackers to potentially read sensitive data in transit.

## Response

Kind: Pod { "apiVersion: v1 kind: Pod metadata: creationTimestamp: null labels: component: kube-apiserver tier: control-plane name: kube-apiserver namespace: kube-system spec: containers: - command: + - kube-apiserver + - --bind-address=192.168.1.1 image: gcr.io/google_containers/kube-apiserver-amd64:v1.6.0 ...", }
