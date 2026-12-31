# GCP Storage Bucket storing Vertex AI model
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000933
FType: GCP Storage Bucket storing Vertex AI model
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-bucket-storing-vertex-ai-model

## Description

GCP Google Cloud Storage (GCS) buckets storing Vertex AI models could pose a significant security risk. These buckets, often containing sensitive intellectual property, become accessible to unauthorized individuals if misconfigured. Vertex AI models, excluding AutoML models, are stored within GCS buckets. Improper configuration, such as insufficient access controls, allows malicious actors to download the models, potentially leading to intellectual property theft, unauthorized model usage, and revenue loss. Attackers could reverse-engineer the model, replicate its functionality, or use it for malicious purposes. The impact of this misconfiguration is the potential exposure of sensitive AI models, resulting in significant financial losses, reputational damage, and competitive disadvantages. Maintaining strict access controls to GCS buckets is crucial to protect intellectual property and prevent unauthorized access. Properly configured storage ensures confidentiality and integrity of valuable AI assets. To mitigate this risk, ensure all GCS buckets storing Vertex AI models have private access settings. Regularly review and audit bucket permissions, restricting access only to authorized users and services. Employ strong authentication and authorization mechanisms, including multi-factor authentication, to further strengthen security.

## Remediation

Review and validate the Vertex AI models are stored in the right Storage buckets. Move and/or delete the model and other related artifacts if they are found in an unexpected location. Review how the model was uploaded to an unauthorised/unapproved storage bucket.
