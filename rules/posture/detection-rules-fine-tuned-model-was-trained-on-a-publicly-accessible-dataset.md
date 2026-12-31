# Fine-Tuned Model Was Trained on a Publicly Accessible Dataset
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AWS_BEDROCK_CUSTOM_MODEL; VERTEX_AI_AIPLATFORM_MODEL
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/fine-tuned-model-was-trained-on-a-publicly-accessible-dataset

## Description

The training dataset for a fine-tuned model was found to be publicly readable on a storage asset. This misconfiguration presents a significant security risk, as unauthorized individuals could access and analyze the dataset, potentially leading to data breaches, exposure of sensitive or proprietary information, or reverse engineering of the model's functionality. Ensuring the confidentiality and security of training datasets is critical to maintaining the integrity and trustworthiness of AI models.

## Remediation

Manual steps: AWS Bedrock Custom Model - Delete the Bedrock Custom Model: Navigate to the Amazon Bedrock console. In the left navigation pane, choose Custom models. Select the {entity} model. Choose Delete and confirm the deletion. Remove the public access permissions over the dataset and finetune the model again. AWS Bedrock Custom Model - Revoke access to the training dataset: Navigate to the Amazon S3 console. Select the bucket {entity}. Go to the Permissions tab. Under Block public access (bucket settings), ensure that all settings are enabled to block all public access. Under Access Control List (ACL), ensure that no public access is granted. Under Bucket Policy, verify that the policy does not allow public access. If it does, edit the policy to remove the statements that grant public access. This procedure will revoke all public access to the bucket. GCP Vertex AI Model - Delete the Vertex AI Model: Navigate to the Vertex AI section in the Google Cloud Console. In the left navigation pane, click on Model Registry under the Deploy and use section. Locate the model {entity}. Select the model by clicking the checkbox next to it. Check if the model is deployed by clicking the model name, and navigating to Deploy & test tab. If the model is deploy to an endpoint select Undeploy model Return to Model Registry</>, click the Delete Model for the relevant model and confirm the deletion. GCP Vertex AI Model - Revoke access to the training dataset: Navigate to the GCP Cloud Storage console. Select the bucket {entity}. Go to the Permissions tab. Under Public access, select Prevent public access. Click on Confirm. This procedure will revoke all public access to the bucket.
