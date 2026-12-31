# GCP Storage buckets are publicly accessible to all authenticated users
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000101
FType: GCP Storage buckets are publicly accessible to all authenticated users
GenFinding: yes
Tactic: TA0010 (TA0010)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-buckets-are-publicly-accessible-to-all-authenticated-users

## Description

Publicly accessible GCP Google Cloud Storage buckets pose a significant security risk, allowing unauthorized authenticated users to access sensitive data. This misconfiguration exposes critical business information to any individual with Google authentication. Google Cloud Storage buckets control access through Identity and Access Management (IAM) for bucket-level access and Access Control Lists (ACLs) for individual objects. However, if a bucket is configured for public access, these controls are bypassed, enabling attackers to download or modify data without proper authorization. This could lead to data breaches, intellectual property theft, or regulatory non-compliance. The impact of this misconfiguration is widespread data exposure, potentially resulting in significant financial loss, reputational damage, and legal penalties. Restricting public access to only authorized users is crucial for maintaining data confidentiality and integrity. Properly configured IAM roles and ACLs ensure only designated individuals or services can access specific buckets and objects. To remediate this risk, ensure all Google Cloud Storage buckets have restricted access. Implement least privilege access control using IAM, granting only necessary permissions to users and services. Regularly review and audit bucket configurations and ACLs to identify and address any misconfigurations. Employ strong authentication mechanisms and regularly monitor access logs for suspicious activity.

## Remediation

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: Login to GCP Portal Go to Storage (Left Panel) Click Browse Choose the identified Storage bucket whose ACL needs to be modified Click on SHOW INFO PANEL button Check all the ACL groups and make sure that the none of them are set to 'allAuthenticatedUsers'
