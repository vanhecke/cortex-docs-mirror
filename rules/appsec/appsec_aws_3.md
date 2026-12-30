# AWS EBS volumes are not encrypted misconfiguration detected in code

ID: appsec/appsec_aws_3
Severity: High
Tags: cortex-cloud, appsec

Encrypting EBS volumes ensures that replicated copies of your images are secure even if they are accidentally exposed. AWS EBS encryption uses AWS KMS customer master keys (CMK) when creating encrypted volumes and snapshots. Storing EBS volumes in their encrypted state reduces the risk of data exposure or data loss. We recommend you encrypt all data stored in the EBS.

## Response

{ "Resources: NewVolume: Type: AWS::EC2::Volume Properties: ... + Encrypted: true", }
