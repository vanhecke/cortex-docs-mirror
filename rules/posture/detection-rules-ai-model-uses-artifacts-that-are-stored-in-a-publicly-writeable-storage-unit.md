# AI Model Uses Artifacts That Are Stored in a Publicly Writeable Storage Unit
Sev: High
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AMAZON_SAGEMAKER_MODEL_ARTIFACT; VERTEX_AI_AIPLATFORM_MODEL
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1195 (T1195)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-model-uses-artifacts-that-are-stored-in-a-publicly-writeable-storage-unit

## Description

The AI model uses artifacts that are stored in a publicly writeable storage unit. This misconfiguration poses a risk of model poisoning, where malicious actors could modify the artifact files, altering the model's behavior and compromising its integrity. Ensuring proper access controls is critical to maintaining the reliability and trustworthiness of AI models. This exposure enables a model poisoning attack. Model poisoning occurs when an attacker manipulates the training data of an AI model so that it incorporates incorrect patterns and biases. This is typically achieved by introducing or amplifying malicious data in the dataset that the model trains on. As the model learns from this tainted data, it begins to produce erroneous or skewed outputs. These corrupted outputs can manifest as reduced accuracy, misclassifications, or functional impairments across the model's applications, ultimately compromising the reliability and effectiveness of AI-driven decisions.

## Remediation

Manual steps: AWS SageMaker Model Artifact - Remove write access from the bucket hosting the model artifacts: Navigate to the Amazon S3 console. Select the bucket {entity}. Go to the Permissions tab. Under Block public access (bucket settings), ensure that all settings are enabled to block all public access. Under Access Control List (ACL), ensure that no public access is granted. Under Bucket Policy, verify that the policy does not allow public access. If it does, edit the policy to remove the statements that grant public write access. Recreate the model using valid, sanitized artifacts that were not stored in a publicly writable bucket. GCP Vertex AI Model - Remove write access from the bucket hosting the model artifacts: Navigate to the GCP Cloud Storage console. Select the bucket {entity}. Go to the Permissions tab. Under Public access, select Prevent public access. Click on Confirm. This procedure will revoke all public access to the bucket. Recreate the model using valid, sanitized artifacts that were not stored in a publicly writable bucket.
