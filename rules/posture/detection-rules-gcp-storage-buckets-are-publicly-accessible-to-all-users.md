# GCP Storage buckets are publicly accessible to all users
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000140
FType: GCP Storage buckets are publicly accessible to all users
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-buckets-are-publicly-accessible-to-all-users

## Description

Publicly accessible GCP Google Cloud Storage buckets expose sensitive data to unauthorized users. This misconfiguration allows anyone on the internet to access stored information without authentication or authorization. Google Cloud Storage buckets are configured with access control lists (ACLs) and Identity and Access Management (IAM) roles. Incorrectly configured ACLs or IAM permissions can unintentionally grant public read access to buckets or individual objects. Attackers could exploit this to download sensitive data, leading to data breaches and regulatory violations. The impact of this misconfiguration includes data loss, intellectual property theft, and reputational damage. Maintaining strict access control is crucial for data protection and compliance. Restricting access to only authorized users and services minimizes the attack surface and mitigates data breaches. To remediate, ensure all storage buckets have restricted access. Regularly review and audit IAM permissions and ACLs, revoking any unnecessary public access. Implement least privilege access, granting only the necessary permissions to specific users or services. Use Cloud Storage bucket lifecycle management to delete obsolete data.

## Remediation

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: To revoke public access to a bucket, either enable "Public access prevention" or edit/remove any permissions granted to 'allUsers' on a bucket. To edit/remove permissions granted over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. Edit/remove any permissions granted to 'allUsers' To prevent public access over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. In the Public access card, click "Prevent public access" to enforce public access prevention.
