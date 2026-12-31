# GCP Storage Buckets with publicly accessible GCP logs
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000099
FType: GCP Storage Buckets with publicly accessible GCP logs
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-buckets-with-publicly-accessible-gcp-logs

## Description

Publicly accessible Google Cloud Storage (GCS) buckets containing Stackdriver logs pose a significant security risk. Unauthorized access to these logs could expose sensitive information, including application secrets, configuration details, and user data. Stackdriver Logging, a core GCP service, stores and manages logs from various GCP resources, including GCS buckets. Incorrectly configured bucket permissions allow anyone to access these logs via web association, bypassing authentication and authorization mechanisms. This misconfiguration could lead to data breaches, regulatory non-compliance, and reputational damage. Attackers could exploit this to gain insights into system architecture, identify vulnerabilities, and potentially compromise other GCP resources. The impact of this misconfiguration is the exposure of sensitive data, potentially leading to significant financial loss, legal repercussions, and erosion of customer trust. Restricting access to Stackdriver logs is crucial for maintaining data confidentiality and integrity. Implementing robust access controls prevents unauthorized data retrieval and reduces the attack surface. To mitigate this risk, ensure that only authorized users and services have access to the Stackdriver logs stored in GCS buckets. Implement strong Identity and Access Management (IAM) controls, granting only necessary permissions. Regularly review and audit bucket permissions, promptly removing unnecessary access. Leverage principle of least privilege, assigning only the minimum permissions required for legitimate access to the data.

## Remediation

To set an ACL, please refer to the URL given below. Make sure that no ACL is set to allow 'allUsers' or 'allAuthenticatedUsers' for the reported bucket. https://cloud.google.com/storage/docs/access-control/create-manage-lists#set-an-acl
