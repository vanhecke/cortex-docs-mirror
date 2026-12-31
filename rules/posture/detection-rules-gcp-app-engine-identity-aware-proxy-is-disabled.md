# GCP App Engine Identity-Aware Proxy is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_APP_ENGINE_APPLICATION
Clouds: GCP
FID: 60000570
FType: GCP App Engine Identity-Aware Proxy is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-app-engine-identity-aware-proxy-is-disabled

## Description

GCP App Engine applications with Identity-Aware Proxy(IAP) disabled will exposes applications them to unauthorized access. IAP provides strong authentication and authorization, protecting applications from malicious actors. IAP secures App Engine applications by enforcing access control policies. Disabling it removes this critical layer of security, allowing anyone to access your application without proper authentication. This lack of protection increases the risk of data breaches, application compromise, and other security incidents. An unsecured App Engine application could lead to data exfiltration, application modification, or service disruption. Enabling IAP ensures only authorized users can access the application, thus mitigating these risks and maintaining data integrity and confidentiality. This best practice is crucial for compliance and preventing potential security breaches. To remediate, enable IAP for all App Engine applications. Configure IAP to integrate with your identity provider and enforce appropriate access control rules. Regularly review and update your IAP configurations to maintain optimal security posture.

## Remediation

To enabled IAP for a GCP project follow the below steps provided, Link: https://cloud.google.com/iap/docs/app-engine-quickstart#enabling_iap
