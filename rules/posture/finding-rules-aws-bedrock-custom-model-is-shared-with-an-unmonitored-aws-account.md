# AWS Bedrock Custom Model Is Shared with an Unmonitored AWS Account
Sev: Medium
Type: Finding
Cat: (uncategorized)
Module: AISPM
Assets: AWS_BEDROCK_CUSTOM_MODEL
Clouds: AWS
FID: 110000011
FType: AWS Bedrock Custom Model is shared with an unmonitored AWS account
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/aws-bedrock-custom-model-is-shared-with-an-unmonitored-aws-account

## Description

An AWS Bedrock custom model is shared through AWS Resource Access Manager (RAM) with an AWS account that is not onboarded to Cortex Cloud. Because the recipient account is outside the monitored environment, there is no visibility into who can invoke the model there, which can expose the training data, intellectual property, and business logic encoded in the model weights. Custom models should only be shared with trusted, monitored accounts on a need-to-use basis.
