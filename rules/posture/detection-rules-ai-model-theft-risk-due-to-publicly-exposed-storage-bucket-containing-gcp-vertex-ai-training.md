# AI model theft risk due to publicly exposed Storage Bucket containing GCP Vertex AI training pipeline output model
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60001388
FType: AI model theft risk due to publicly exposed Storage Bucket containing GCP Vertex AI training pipeline output model
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-model-theft-risk-due-to-publicly-exposed-storage-bucket-containing-gcp-vertex-ai-training

## Description

Publicly exposed GCP storage buckets containing GCP Vertex AI training pipeline output models pose a significant risk of sensitive model data theft. Unauthorized access to these buckets could lead to intellectual property loss and potential data breaches. Attackers could exploit this attack path by accessing publicly exposed storage buckets. Compromised models could be reverse-engineered, copied, or used for malicious purposes, resulting in financial loss, reputational damage, and competitive disadvantage. The risk increases with the sensitivity of the data used to train the model. Mitigate this risk by implementing robust access controls on storage buckets. Restrict access to only authorized users and services using appropriate Identity and Access Management ('IAM') roles. Regularly review and audit bucket permissions to ensure they align with least privilege principles. Immediately restrict access to the affected storage bucket by setting appropriate permissions. Adopt a least privilege approach to access control, regularly auditing and reviewing bucket permissions to prevent unauthorized access and maintain data confidentiality.

## Remediation

[PUBLIC_ACCESS] To remove public access from a bucket, either enable "Public access prevention" or edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' on a bucket. To edit/remove permissions granted over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. Edit/remove any permissions granted to 'allUsers' and 'allAuthenticatedUsers' To prevent public access over the bucket, follow the instructions below: Login to GCP Portal Go to the Cloud Storage Buckets page. Go to Buckets Click on the Storage bucket for which alert has been generated Select the Permissions tab near the top of the page. In the Public access card, click 'Prevent public access' to enforce public access prevention. [MISCONFIGURATION] Review and validate that the Vertex AI training pipeline output models are stored in the right Storage buckets. Move and/or delete the model and other related artifacts if they are found in an unexpected location. Review how the Vertex AI training pipeline was configured to output to an unauthorized/unapproved storage bucket.
