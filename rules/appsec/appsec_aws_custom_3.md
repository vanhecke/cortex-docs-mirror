# Not all data stored in the EBS snapshot is securely encrypted misconfiguration detected in code
RuleID: APPSEC_AWS_CUSTOM_3
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: Terraform
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-custom-3

## Impact

EBS snapshots must be encrypted, as they often include sensitive information, customer PII or CPNI. Amazon EBS encryption uses AWS Key Management Service (AWS KMS) customer master keys (CMK) when creating encrypted volumes and snapshots. With EBS encryption enabled, you no longer have to build, maintain, and secure your own key management infrastructure.

## How to Fix

Resource: aws_ebs_snapshot Arguments: encrypted - Whether the snapshot is encrypted. Example fix: { "resource "aws_ebs_snapshot" "example" { volume_id = "${aws_ebs_volume.example.id}" + encrypted = true ... } }
