# AI Model Uses Artifacts Generated from Training on External Data
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AMAZON_SAGEMAKER_MODEL_ARTIFACT; AWS_BEDROCK_CUSTOM_MODEL
Clouds: AWS
GenFinding: no
Tactic: TA0007 (TA0007)
Tech: T1580 (T1580)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ai-model-uses-artifacts-generated-from-training-on-external-data

## Description

The model is using artifacts that were created using data originating from an external source. Since this dataset resides in an environment not under internal management, there exists a potential risk of a supply chain attack due to limited visibility into the security controls applied within that external account. This exposure enables a model poisoning attack. Model poisoning occurs when an attacker manipulates the training data of an AI model so that it incorporates incorrect patterns and biases. This is typically achieved by introducing or amplifying malicious data in the dataset that the model trains on. As the model learns from this tainted data, it begins to produce erroneous or skewed outputs. These corrupted outputs can manifest as reduced accuracy, misclassifications, or functional impairments across the model's applications, ultimately compromising the reliability and effectiveness of AI-driven decisions.

## Remediation

Manual steps: AWS Bedrock Custom Model - Delete the Bedrock Custom Model: Navigate to the Amazon Bedrock console. In the left navigation pane, Under Foundation models choose Custom models (Distillation, Fine-tuning, Continued pre-training). Select the {entity} model. Choose Delete and confirm the deletion. If needed, store the relevant datasets in a local account and finetune the model again. AWS SageMaker Model Artifact - Delete the Sagemaker Model: Navigate to the Amazon SageMaker AI console. In the left navigation pane, Under Inference choose Models. Select the {entity} model. Choose Delete under Actions and confirm the deletion.
