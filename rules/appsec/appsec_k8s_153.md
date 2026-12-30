# NGINX Ingress has annotation snippets misconfiguration detected in code

ID: appsec/appsec_k8s_153
Severity: Low
Tags: cortex-cloud, appsec

Allowing custom snippet annotations in ingress-nginx enables a user, who can create or update ingress objects, to obtain all secrets in the cluster. The safest way is to disallow any usage of annotation snippets. Learn more around CVE-2021-25742

## Response

{ "apiVersion: networking.k8s.io/v1 kind: Ingress metadata: name: app-ingress annotations: - nginx.ingress.kubernetes.io/server-snippet: | - location / { - return 200 'OK'; - } kubernetes.io/ingress.class: "nginx" spec: rules: - http: paths: - path: /exp pathType: Prefix backend: service: name: some-service port: number: 1234", }
