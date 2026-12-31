# NGINX Ingress has annotation snippets misconfiguration detected in code
RuleID: APPSEC_K8S_153
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Helm, Kubernetes, Kustomize
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-k8s-153

## Impact

Allowing custom snippet annotations in ingress-nginx enables a user, who can create or update ingress objects, to obtain all secrets in the cluster. The safest way is to disallow any usage of annotation snippets. Learn more around CVE-2021-25742

## How to Fix

{ "apiVersion: networking.k8s.io/v1 kind: Ingress metadata: name: app-ingress annotations: - nginx.ingress.kubernetes.io/server-snippet: | - location / { - return 200 'OK'; - } kubernetes.io/ingress.class: "nginx" spec: rules: - http: paths: - path: /exp pathType: Prefix backend: service: name: some-service port: number: 1234", }
