# Not all data stored in the EBS snapshot is securely encrypted misconfiguration detected in code

ID: appsec/appsec_aws_custom_3
Severity: Medium
Tags: cortex-cloud, appsec

EBS snapshots must be encrypted, as they often include sensitive information, customer PII or CPNI. Amazon EBS encryption uses AWS Key Management Service (AWS KMS) customer master keys (CMK) when creating encrypted volumes and snapshots. With EBS encryption enabled, you no longer have to build, maintain, and secure your own key management infrastructure.

## Response

Resource: aws_ebs_snapshot Arguments: encrypted - Whether the snapshot is encrypted. Example fix: { "resource "aws_ebs_snapshot" "example" { volume_id = "${aws_ebs_volume.example.id}" + encrypted = true ... } }
