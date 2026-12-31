# GCP KMS crypto key is anonymously accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_KMS_CRYPTO_KEYS
Clouds: GCP
FID: 60000629
FType: GCP KMS crypto key is anonymously accessible
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1078 (T1078)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-kms-crypto-key-is-anonymously-accessible

## Description

Publicly or anonymously accessible KMS crypto keys present a significant security risk. This misconfiguration allows unauthorized access to sensitive encryption keys, potentially leading to data breaches and unauthorized decryption. The KMS service allows granular control over access to encryption keys through IAM roles and bindings. However, granting permissions such as 'allUsers' or 'allAuthenticatedUsers' to a KMS key effectively makes it publicly accessible. An attacker could exploit this misconfiguration to access and decrypt sensitive data without requiring any authentication. The impact of this misconfiguration is significant, enabling attackers to steal, modify, or delete encrypted data. This could result in data loss, regulatory fines, and reputational damage. Restricting access to only authorized users and services ensures confidentiality and integrity of encrypted data. To mitigate this, explicitly define IAM roles and members with least privilege access for each KMS key. Regularly review and audit IAM policies, revoking unnecessary permissions. Never grant 'allUsers' or 'allAuthenticatedUsers' access to any KMS key. Utilize strong access controls and implement a robust monitoring system to detect unauthorized access attempts.

## Remediation

Manual steps: Google Cloud KMS Crypto Keys - Manual remediation steps: Granting/revoking access for the KMS key is only supported by CLI. To remediate run the below CLI command. List all the cryptokeys which has overly permissive IAM bindings, gcloud asset search-all-iam-policies --asset-types=cloudkms.googleapis.com/CryptoKey --query="policy:(allUsers OR allAuthenticatedUsers)" Revoke access for allUsers and allAuthenticatedUsers by deleting the KMS key IAM policy binding with the command below. gcloud kms keys remove-iam-policy-binding [key_name] --keyring='[key_ring_name]' --location='[location]' --member='[allUsers/allAuthenticatedUsers]' --role='[role]' Refer to the following URL for more information on "remove-iam-policy-binding" command. https://cloud.google.com/sdk/gcloud/reference/projects/remove-iam-policy-binding
