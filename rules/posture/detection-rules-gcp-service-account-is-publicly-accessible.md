# GCP Service account is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: GCP
FID: 60000878
FType: GCP Service account is publicly accessible
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-service-account-is-publicly-accessible

## Description

Publicly accessible GCP service accounts pose a significant security risk. Unrestricted access granted to 'allUsers' or 'allAuthenticatedUsers' allows unauthorized individuals to exploit the service account's permissions. GCP service accounts manage application and workload access within a project. Granting broad access, such as to 'allUsers' or 'allAuthenticatedUsers', bypasses least privilege principles. This misconfiguration enables malicious actors to potentially access sensitive data or resources, leading to data breaches or unauthorized modifications. The impact of this misconfiguration includes data loss, unauthorized resource modification, and potential account compromise. Following the principle of least privilege by limiting access to only necessary entities is crucial to maintain security. Restricting access minimizes the potential damage from compromised credentials. To remediate this risk, implement least privilege by granting only necessary permissions to specific service accounts. Avoid granting permissions to 'allUsers' or 'allAuthenticatedUsers'. Regularly review and revoke unnecessary permissions. Restrict access to the service account through appropriate network configurations and Identity and Access Management (IAM) roles.

## Remediation

Manual steps: Google Cloud IAM Service Account - Manual remediation steps: To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to the GCP console Navigate to the 'IAM and Admin' service (Left Panel) Go to 'Service Accounts' Click on the alerting service account Under the 'PERMISSIONS' tab, select the 'VIEW BY PRINCIPALS' tab Select the entries with 'allUsers' or 'allAuthenticatedUsers' Click on the 'REMOVE ACCESS' to revoke access from 'allusers'/'allAuthenticatedUsers' Click on 'CONFIRM'
