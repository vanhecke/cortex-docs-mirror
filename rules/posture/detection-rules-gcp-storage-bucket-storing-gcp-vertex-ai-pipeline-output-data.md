# GCP Storage Bucket storing GCP Vertex AI pipeline output data
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000932
FType: GCP Storage Bucket storing GCP Vertex AI pipeline output data
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-bucket-storing-gcp-vertex-ai-pipeline-output-data

## Description

GCP Google Cloud Storage (GCS) buckets storing sensitive GCP Vertex AI pipeline output data could pose a significant security risk. These buckets, if improperly configured, could allow unauthorized access to confidential intellectual property, including AI models. GCP Vertex AI pipeline output data is stored in GCS buckets. A misconfiguration, such as insufficient access controls or public access, exposes this sensitive data to attackers. This could lead to data breaches, intellectual property theft, and potential model compromise, impacting the organization's competitive advantage and reputation. The impact of this misconfiguration includes unauthorized access to sensitive AI models and data, potentially leading to financial losses, regulatory fines, and reputational damage. Restricting access to only authorized personnel and systems is crucial to maintain data confidentiality and prevent unauthorized access. To mitigate this risk, ensure all GCS buckets storing Vertex AI pipeline output data have appropriate access controls. Regularly audit bucket permissions, removing any unnecessary access grants. Implement strong authentication and authorization mechanisms, and consider using private Google Cloud networks for enhanced security.

## Remediation

Review and validate the GCP Vertex AI pipeline output data is stored in the right Storage bucket. Move and/or delete the output data if it is found in an unexpected location. Review how the Vertex AI pipeline was configured to output to an unauthorised/unapproved storage bucket.
