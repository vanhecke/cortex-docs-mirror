# AI Model Is Inactive
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AMAZON_SAGEMAKER_MODEL_ARTIFACT; AWS_BEDROCK_CUSTOM_MODEL; AWS_BEDROCK_FOUNDATION_MODEL; AZURE_OPEN_AI_MODEL; VERTEX_AI_AIPLATFORM_MODEL
Clouds: AWS; AZURE; GCP
GenFinding: no
Tactic: TA0042 (TA0042)
Tech: T1586 (T1586)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-model-is-inactive

## Description

The AI model is inactive. Inactive AI assets increase the attack surface available for adversaries and should be removed.

## Remediation

Manual steps: AWS Bedrock Foundation Model - Revoke Access to the Bedrock Foundation Model: Navigate to the Amazon Bedrock console. In the left navigation pane, under Bedrock configurations, choose Model access. Locate the foundation model {entity} in the list of models with granted access. Choose Modify model access, clear the checkbox next to {entity}, and proceed through the wizard. Choose Submit to revoke access so the inactive model is no longer enabled in the account. AWS Bedrock Custom Model - Delete the Bedrock Custom Model: Navigate to the Amazon Bedrock console. In the left navigation pane, Under Foundation models choose Custom models (Distillation, Fine-tuning, Continued pre-training). Select the {entity} model. Choose Delete and confirm the deletion. AWS SageMaker Model Artifact - Delete the Sagemaker Model: Navigate to the Amazon SageMaker AI console. In the left navigation pane, Under Inference choose Models. Select the {entity} model. Choose Delete under Actions and confirm the deletion. GCP Vertex AI Model - Delete the Vertex AI Model: Navigate to the Vertex AI section in the Google Cloud Console. In the left navigation pane, click on Model Registry under the Deploy and use section. Locate the model {entity}. Select the model by clicking the checkbox next to it. Check if the model is deployed by clicking the model name, and navigating to Deploy & test tab. If the model is deploy to an endpoint select Undeploy model Return to Model Registry</>, click the Delete Model for the relevant model and confirm the deletion. Azure Open AI Model - Delete the Azure OpenAI Model: Navigate to the Azure AI Foundry section in the Azure Cloud Portal. In the left navigation pane, click on Azure OpenAI under the Use with AI Foundry section. Locate the model {entity}. Select the model by clicking the checkbox next to it, click Delete and confirm the deletion.
