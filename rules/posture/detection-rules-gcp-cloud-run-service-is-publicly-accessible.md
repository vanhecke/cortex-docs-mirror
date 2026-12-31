# GCP Cloud Run service is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_RUN_SERVICE
Clouds: GCP
FID: 60000722
FType: GCP Cloud Run service is publicly accessible
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-run-service-is-publicly-accessible

## Description

Publicly accessible GCP Cloud Run services pose a significant security risk, allowing unauthorized access to sensitive data and potential service disruptions. Cloud Run services are configured to allow invocation via HTTP requests. Granting the 'Cloud Run Invoker' permission to 'allUsers' or 'allAuthenticatedUsers' exposes the service to the public internet. Attackers could exploit this misconfiguration to gain unauthorized access, leading to data breaches, service disruption, or malicious code execution. The impact ofthis misconfiguration includes data breaches, unauthorized resource access, and potential service compromise. Restricting access to only authorized users and services ensures that only legitimate requests can interact with the Cloud Run service, mitigating these risks. Least privilege access control is crucial for enhanced security. To remediate this, restrict access to the Cloud Run service. Grant the 'Cloud Run Invoker' role only to specific service accounts or users as needed, and avoid granting it to 'allUsers' or 'allAuthenticatedUsers' unless explicitly required for a publicly accessible API. Regularly review and update permissions to maintain a strong security posture.

## Remediation

Manual steps: Google Cloud Run Service - Manual remediation steps: It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', refer to the following URL: https://cloud.google.com/run/docs/securing/managing-access#remove-principals
