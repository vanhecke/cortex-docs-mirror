# AI Component Trained on External Data Source

ID: posture/finding-rules-ai-component-trained-on-external-data-source-aws-bedrock-custom-model-5f1b6a6f
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This Bedrock custom model was trained on data stored outside the organization. Training on external data introduces supply chain risk due to limited visibility into how that data is controlled. External data may contain inaccuracies, malicious payloads, or poisoned samples, compromising the integrity and trustworthiness of the model's outputs.
