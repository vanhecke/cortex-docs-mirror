# NGINX Ingress has annotation snippets which contain alias statements misconfiguration detected in co
RuleID: APPSEC_K8S_154
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Helm, Kubernetes, Kustomize
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-k8s-154

## Impact

Allowing custom snippet annotations in ingress-nginx enables a user, who can create or update ingress objects, to obtain all secrets in the cluster. To still allow users leveraging the snippet feature it is recommend to remove any usage of alias. Learn more around CVE-2021-25742

## How to Fix

{ "apiVersion: networking.k8s.io/v1 kind: Ingress metadata: name: example-ingress namespace: developer annotations: kubernetes.io/ingress.class: nginx nginx.ingress.kubernetes.io/rewrite-target: /$2 nginx.ingress.kubernetes.io/server-snippet: | location ^~ "/test" { default_type 'text/plain'; - alias /var/run; } spec: rules: - http: paths: - path: /test pathType: Prefix backend: service: name: web port: number: 8080", }
