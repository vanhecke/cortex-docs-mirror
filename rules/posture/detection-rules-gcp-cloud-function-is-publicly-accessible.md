# GCP Cloud Function is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60000721
FType: GCP Cloud Function is publicly accessible
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1648 (T1648)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-function-is-publicly-accessible

## Description

Publicly accessible GCP Google Cloud Functions pose a significant security risk. Unsecured cloud functions can be invoked by unauthorized users, potentially leading to data breaches or service disruptions. Cloud Functions, by default, should not be publicly accessible. Enabling public access without proper authentication and authorization mechanisms exposes the function to malicious actors. Attackers could exploit this misconfiguration to execute arbitrary code, access sensitive data, or perform denial-of-service attacks. The impact of this misconfiguration could range from unauthorized data access and modification to complete system compromise. Restricting access to only authorized users and services through appropriate authentication and authorization mechanisms is crucial for maintaining data confidentiality, integrity, and availability. To remediate this risk, ensure Cloud Functions are configured with appropriate Identity and Access Management (IAM) roles. Grant only the necessary roles to specific service accounts or users. Regularly review and audit the access granted to Cloud Functions to maintain a strong security posture.

## Remediation

Manual steps: Google Cloud Function - Manual remediation steps: It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE'
