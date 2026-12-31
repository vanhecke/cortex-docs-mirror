# GCP Storage Bucket storing GCP Vertex AI training pipeline output model
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_STORAGE_BUCKET
Clouds: GCP
FID: 60000934
FType: GCP Storage Bucket storing GCP Vertex AI training pipeline output model
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-storage-bucket-storing-gcp-vertex-ai-training-pipeline-output-model

## Description

GCP Google Cloud Storage (GCS) buckets storing GCP Vertex AI training pipeline output models could pose a significant security risk. These models represent sensitive intellectual property, and their exposure could lead to unauthorized access and intellectual property theft. GCP Vertex AI training pipelines output models are stored in GCS buckets. Incorrect bucket access configurations, such as publicly accessible permissions, allow unauthorized individuals or malicious actors to download and potentially misuse these sensitive models. This exposes the organization to data breaches, intellectual property theft, and potential financial losses. Unauthorized access to these models could result in significant financial and reputational damage. Maintaining strict access control over GCS buckets containing sensitive AI models is crucial for data protection and preventing malicious exploitation. Implementing robust access controls reduces the risk of data breaches and safeguards intellectual property. To mitigate this risk, enforce the principle of least privilege. Configure GCS buckets with private access, granting only necessary permissions to authorized users and services. Regularly audit bucket access controls and proactively identify and remediate any misconfigurations.

## Remediation

Manual steps: Google Cloud Storage Bucket - Manual remediation steps: Review and validate the Vertex AI training pipeline output models are stored in the right Storage buckets. Move and/or delete the model and other related artifacts if they are found in an unexpected location. Review how the Vertex AI training pipeline was configured to output to an unauthorised/unapproved storage bucket.
