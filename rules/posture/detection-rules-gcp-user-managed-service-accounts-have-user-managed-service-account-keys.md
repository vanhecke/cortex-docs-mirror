# GCP User managed service accounts have user managed service account keys
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT_KEY
Clouds: GCP
FID: 60000142
FType: GCP User managed service accounts have user managed service account keys
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-user-managed-service-accounts-have-user-managed-service-account-keys

## Description

User-managed service account keys for Google Cloud Platform (GCP) service accounts present a significant security risk, increasing the likelihood of key leakage and unauthorized access. User-managed service account keys, unlike Google-managed keys, allow downloading and direct control by users. This control, while offering flexibility, introduces vulnerabilities. Accidental exposure through insecure practices such as committing keys to source code repositories or leaving them in publicly accessible locations can lead to account compromise and potential data breaches. Attackers gaining access to these keys could perform unauthorized actions within the GCP environment. Compromised service account keys could result in data exfiltration, unauthorized resource modifications, and complete account takeover. Using Google-managed keys eliminates the risk of key leakage as they are not downloadable, enforcing a more secure key management lifecycle. This best practice aligns with the principle of least privilege and reduces the attack surface. To mitigate this risk, organizations should enforce the use of Google-managed service account keys wherever possible. Regularly review and audit service account key usage. Implement secure coding practices to prevent accidental key exposure and educate developers on the risks associated with handling service account credentials.

## Remediation

Manual steps: Google Cloud IAM Service Account Key - Manual remediation steps: Follow the below mentioned URL to delete user managed service account keys: https://cloud.google.com/iam/docs/creating-managing-service-account-keys#deleting
