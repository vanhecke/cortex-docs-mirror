# Sensitive data exposure risk due to publicly exposed Storage Bucket containing GCP Vertex AI pipeline output data
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60001386
FType: Sensitive data exposure risk due to publicly exposed Storage Bucket containing GCP Vertex AI pipeline output data
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/sensitive-data-exposure-risk-due-to-publicly-exposed-storage-bucket-containing-gcp-vertex-ai

## Description

Publicly accessible Google Cloud Storage (GCS) buckets storing Google Vertex AI pipeline outputs pose a significant data exposure risk. Unauthorized access could compromise sensitive model artifacts and logs, leading to intellectual property theft and data breaches. Attackers could exploit misconfigured bucket permissions, specifically the 'storage.objects.list' and 'storage.objects.get' permissions, to enumerate and download sensitive data. This exposes the organization to potential regulatory fines and reputational damage. Successful exploitation could result in the theft of valuable intellectual property or confidential business data. Mitigation involves implementing least privilege access controls. Ensure only authorized users and services possess necessary permissions, such as 'storage.objects.get' for data retrieval. Regularly audit bucket permissions and configurations to identify and remediate misconfigurations promptly. Immediately review and restrict GCS bucket permissions. Grant only the minimum necessary permissions required for legitimate access. Implement robust access control lists (ACLs) and utilize Identity and Access Management (IAM) roles effectively for granular control.

## Remediation

[PUBLIC_ACCESS] To remove public access from a bucket, either enable "Public access prevention" or edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' on a bucket. To edit/remove permissions granted over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. Edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' To prevent public access over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. In the Public access card, click 'Prevent public access' to enforce public access prevention. [MISCONFIGURATION] Review and validate that the GCP Vertex AI pipeline output data is stored in the right Storage bucket. Move and/or delete the output data if it is found in an unexpected location. Review how the Vertex AI pipeline was configured to output to an unauthorized/unapproved storage bucket.
