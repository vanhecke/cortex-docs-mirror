# EFS volumes in ECS task definitions do not have encryption in transit enabled misconfiguration detec
RuleID: APPSEC_AWS_97
Sev: HIGH
Cat: Storage
Subcat: Encryption
FW: CloudFormation, Serverless, Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-97

## Impact

This check examines ECS tasks, and checks the definitions for EFS and if attached that the transit is encrypted.

## How to Fix

Resource: AWS::ECS::TaskDefinition Arguments: Properties.Volumes.EFSVolumeConfiguration.TransitEncryption.EFSVolumeConfiguration needs to ENABLED if there is an attached EFS. Resources: TaskDefinition: Type: AWS::ECS::TaskDefinition Properties: ... Volumes: - ... EFSVolumeConfiguration: ... + TransitEncryption: "ENABLED"
