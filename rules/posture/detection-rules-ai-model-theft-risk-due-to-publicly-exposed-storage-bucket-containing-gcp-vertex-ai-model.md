# AI model theft risk due to publicly exposed Storage Bucket containing GCP Vertex AI model
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60001387
FType: AI model theft risk due to publicly exposed Storage Bucket containing GCP Vertex AI model
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-model-theft-risk-due-to-publicly-exposed-storage-bucket-containing-gcp-vertex-ai-model

## Description

Publicly exposed GCP storage buckets containing GCP Vertex AI models pose a significant risk of intellectual property theft and data breaches. Unauthorized access to these buckets exposes sensitive model artifacts, potentially leading to the misuse or replication of valuable AI models. Attackers could exploit this attack path by directly accessing the publicly exposed storage bucket. This exposes the AI model to download, analysis, and replication, resulting in the loss of competitive advantage and potential financial damage. Compromised models may also be used maliciously. Mitigate this risk by implementing robust access controls. Restrict bucket access to only authorized users and services using appropriate Identity and Access Management ('IAM') roles. Regularly review and audit bucket permissions to ensure adherence to the principle of least privilege. Immediately remediate by setting appropriate access controls on the storage bucket. Adopt a least privilege approach, granting only necessary permissions to authorized entities. Regularly scan for publicly accessible storage buckets and enforce strong access control policies for all storage resources.

## Remediation

[PUBLIC_ACCESS] To remove public access from a bucket, either enable "Public access prevention" or edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' on a bucket. To edit/remove permissions granted over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. Edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' To prevent public access over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. In the Public access card, click 'Prevent public access' to enforce public access prevention. [MISCONFIGURATION] Review and validate that the Vertex AI models are stored in the right Storage buckets. Move and/or delete the model and other related artifacts if they are found in an unexpected location. Review how the model was uploaded to an unauthorized/unapproved storage bucket.
