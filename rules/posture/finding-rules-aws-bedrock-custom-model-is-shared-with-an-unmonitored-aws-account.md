# AWS Bedrock Custom Model Is Shared with an Unmonitored AWS Account

ID: posture/finding-rules-aws-bedrock-custom-model-is-shared-with-an-unmonitored-aws-account
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

An AWS Bedrock custom model is shared through AWS Resource Access Manager (RAM) with an AWS account that is not onboarded to Cortex Cloud. Because the recipient account is outside the monitored environment, there is no visibility into who can invoke the model there, which can expose the training data, intellectual property, and business logic encoded in the model weights. Custom models should only be shared with trusted, monitored accounts on a need-to-use basis.
