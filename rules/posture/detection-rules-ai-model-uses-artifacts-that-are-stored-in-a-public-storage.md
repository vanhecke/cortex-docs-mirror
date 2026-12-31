# AI Model Uses Artifacts That Are Stored in a Public Storage
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AMAZON_SAGEMAKER_MODEL_ARTIFACT; VERTEX_AI_AIPLATFORM_MODEL
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0007 (TA0007)
Tech: T1580 (T1580)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-model-uses-artifacts-that-are-stored-in-a-public-storage

## Description

The AI model uses artifacts that are stored in a publicly readable storage unit. This presents a security concern as unauthorized individuals can access potentially sensitive, confidential, or proprietary data stored within the model's architecture. Such exposure can lead to data breaches, misuse, or exploitation of the model, emphasizing the need for strict access controls and immediate corrective action to secure the asset.

## Remediation

Manual steps: GCP Vertex AI Model - Revoke public access to Cloud Storage Bucket that stores the artifacts: Navigate to the GCP Cloud Storage console. Select the bucket {entity}. Go to the Permissions tab. Under Public access, select Prevent public access. Click on Confirm. This procedure will revoke all public access to the bucket. AWS SageMaker Model Artifact - Revoke Public Access to the S3 Bucket that stores the artifacts: Navigate to the Amazon S3 console. Select the bucket {entity}. Go to the Permissions tab. Under Block public access (bucket settings), ensure that all settings are enabled to block all public access. Under Access Control List (ACL), ensure that no public access is granted to the bucket. Under Bucket Policy, verify that the policy does not allow public access. If it does, edit the policy to remove the statements that grant public access. This procedure will revoke all public access to the bucket.
