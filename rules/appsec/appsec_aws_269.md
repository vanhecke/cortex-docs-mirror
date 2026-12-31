# Connect Instance Kinesis Video Stream Storage Config is not using CMK for encryption misconfiguratio
RuleID: APPSEC_AWS_269
Sev: MEDIUM
Cat: Storage
Subcat: Encryption
FW: Terraform, Terraform Plan
Prov: AWS
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-aws-269

## Impact

This policy pertains to Amazon Connect instances leveraging Kinesis Video Stream Storage and checks if the Customer Master Key (CMK) is used for encryption. If the CMK is not utilized, the security of the stored video streams can be compromised. CMK allows for stringent access control and monitoring, providing an additional layer of security. Without it, unauthorized individuals can gain access to the video streams, raising potential confidentiality and privacy issues.

## How to Fix

Resource: aws_connect_instance_storage_config Arguments: storage_config.kinesis_video_stream_config.encryption_config.key_id To fix the issue, you should make sure that the AWS Connect Instance Kinesis Video Stream Storage is configured to use a CMK (Customer Master Key) for encryption. resource "aws_connect_instance_storage_config" "pass" { instance_id = aws_connect_instance.pass.id resource_type = "MEDIA_STREAMS" storage_config { kinesis_video_stream_config { prefix = "pass" retention_period_hours = 3 encryption_config { encryption_type = "KMS" + key_id = aws_kms_key.test.arn } } storage_type = "KINESIS_VIDEO_STREAM" } }
