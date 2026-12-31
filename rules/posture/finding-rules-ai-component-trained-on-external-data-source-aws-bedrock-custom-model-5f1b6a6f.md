# AI Component Trained on External Data Source
Sev: Low
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: AWS_BEDROCK_CUSTOM_MODEL
Clouds: AWS
FID: 110000013
FType: AI component trained on external data source
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ai-component-trained-on-external-data-source-aws-bedrock-custom-model-5f1b6a6f

## Description

This Bedrock custom model was trained on data stored outside the organization. Training on external data introduces supply chain risk due to limited visibility into how that data is controlled. External data may contain inaccuracies, malicious payloads, or poisoned samples, compromising the integrity and trustworthiness of the model's outputs.
