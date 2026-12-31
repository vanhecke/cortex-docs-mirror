# NGINX Ingress annotation snippets contains LUA code execution misconfiguration detected in code
RuleID: APPSEC_K8S_152
Sev: LOW
Cat: Kubernetes
Subcat: Native Security Controls
FW: Helm, Kubernetes, Kustomize
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-k8s-152

## Impact

Allowing custom snippet annotations in ingress-nginx enables a user, who can create or update ingress objects, to obtain all secrets in the cluster. To still allow users leveraging the snippet feature it is recommend to remove any usage of LUA code. Learn more around CVE-2021-25742

## How to Fix

{ "apiVersion: networking.k8s.io/v1 kind: Ingress metadata: name: app-ingress annotations: nginx.ingress.kubernetes.io/server-snippet: | - lua_package_path "/etc/nginx/lua/?.lua;;"; location / { return 200 'OK'; } kubernetes.io/ingress.class: "nginx" spec: rules: - http: paths: - path: /exp pathType: Prefix backend: service: name: some-service port: number: 1234", }
