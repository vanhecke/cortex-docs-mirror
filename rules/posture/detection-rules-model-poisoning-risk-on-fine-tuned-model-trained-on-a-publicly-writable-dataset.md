# Model Poisoning Risk on Fine-Tuned Model Trained on a Publicly Writable Dataset
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AWS_BEDROCK_CUSTOM_MODEL; VERTEX_AI_AIPLATFORM_MODEL
Clouds: AWS; GCP
GenFinding: no
Tactic: TA0007 (TA0007)
Tech: T1619 (T1619)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/model-poisoning-risk-on-fine-tuned-model-trained-on-a-publicly-writable-dataset

## Description

A fine-tuned model was trained on a dataset stored in a publicly writable storage asset. This misconfiguration poses a significant risk of model poisoning, where malicious actors could modify the dataset, injecting harmful or biased data that could compromise model integrity, introduce adversarial inputs, or disrupt operations. Ensuring proper access controls and securing training datasets is critical to maintaining the reliability and trustworthiness of AI models. This exposure enables a model poisoning attack. Model poisoning occurs when an attacker manipulates the training data of an AI model so that it incorporates incorrect patterns and biases. This is typically achieved by introducing or amplifying malicious data in the dataset that the model trains on. As the model learns from this tainted data, it begins to produce erroneous or skewed outputs. These corrupted outputs can manifest as reduced accuracy, misclassifications, or functional impairments across the model's applications, ultimately compromising the reliability and effectiveness of AI-driven decisions.

## Remediation

Manual steps: AWS Bedrock Custom Model - Delete the Bedrock Custom Model: Navigate to the Amazon Bedrock console. In the left navigation pane, Under Foundation models choose Custom models (Distillation, Fine-tuning, Continued pre-training). Select the {entity} model. Choose Delete and confirm the deletion. Remove the public write permissions over the dataset and finetune the model again. AWS Bedrock Custom Model - Remove write access from the training dataset: Navigate to the Amazon S3 console. Select the bucket {entity}. Go to the Permissions tab. Under Block public access (bucket settings), ensure that all settings are enabled to block all public access. Under Access Control List (ACL), ensure that no public access is granted. Under Bucket Policy, verify that the policy does not allow public access. If it does, edit the policy to remove the statements that grant public write access. This procedure will revoke all public access to the bucket. GCP Vertex AI Model - Delete the Vertex AI Model: Navigate to the Vertex AI section in the Google Cloud Console. In the left navigation pane, click on Model Registry under the Deploy and use section. Locate the model {entity}. Select the model by clicking the checkbox next to it. Check if the model is deployed by clicking the model name, and navigating to Deploy & test tab. If the model is deploy to an endpoint select Undeploy model Return to Model Registry</>, click the Delete Model for the relevant model and confirm the deletion. GCP Vertex AI Model - Remove write access from the training dataset: Navigate to the GCP Cloud Storage console. Select the bucket {entity}. Go to the Permissions tab. Under Public access, select Prevent public access. Click on Confirm. This procedure will revoke all public access to the bucket.
