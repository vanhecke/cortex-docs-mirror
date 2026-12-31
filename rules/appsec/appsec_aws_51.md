# ECR image tags are not immutable misconfiguration detected in code
RuleID: APPSEC_AWS_51
Sev: LOW
Cat: Storage
Subcat: Versioning
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-51

## Impact

Amazon ECR supports immutable tags, preventing image tags from being overwritten. Tag immutability enables users to rely on the descriptive tags of an image as a mechanism to track and uniquely identify images. By setting an image tag as immutable, developers can use the tag to correlate the deployed image version with the build that produced the image.

## How to Fix

Resource: AWS::ECR::Repository Arguments: Properties.ImageTagMutability - (Optional) The tag mutability setting for the repository. Must be one of: MUTABLE or IMMUTABLE. Defaults to MUTABLE. Resources: MyRepository: Type: AWS::ECR::Repository Properties: ... + ImageTagMutability: "IMMUTABLE"
