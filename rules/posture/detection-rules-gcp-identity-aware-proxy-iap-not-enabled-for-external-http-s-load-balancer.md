# GCP Identity-Aware Proxy (IAP) not enabled for External HTTP(s) Load Balancer
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_EXTERNAL_BACKEND_SERVICE
Clouds: GCP
FID: 60000738
FType: GCP Identity-Aware Proxy (IAP) not enabled for External HTTP(s) Load Balancer
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-identity-aware-proxy-iap-not-enabled-for-external-http-s-load-balancer

## Description

GCP External HTTP(s) Load Balancers without Identity-Aware Proxy (IAP) enabled are vulnerable to unauthorized access. GCP External HTTP(s) Load Balancers route external traffic to backend services. Disabling IAP removes a crucial layer of access control, allowing any user to access the load balancer and potentially the backend services. This misconfiguration exposes sensitive data and applications to unauthorized access and attacks. Compromise could result in data breaches, service disruptions, and lateral movement within the GCP environment. The impact of this misconfiguration is significant, potentially leading to data breaches, unauthorized access to sensitive applications, and disruption of services. Enabling IAP ensures that only authenticated and authorized users can access the load balancer, reducing the attack surface and improving overall security posture. Strong authentication and authorization are fundamental for securing cloud resources. To mitigate this, enable IAP for all External HTTP(s) Load Balancers. Configure IAP to use appropriate authentication methods, such as Google Cloud Identity and Access Management (IAM) roles. Regularly review and update IAP settings to maintain a secure configuration and restrict access based on least privilege principles.

## Remediation

Manual steps: Google Cloud External Backend Service - Manual remediation steps: Follow the below mentioned URL to enable IAP on the external HTTP(S) load balancer: https://cloud.google.com/iap/docs/load-balancer-howto#enable-iap
