# AWS S3 buckets do not have server side encryption misconfiguration detected in code

ID: appsec/appsec_aws_19
Severity: Low
Tags: cortex-cloud, appsec

SSE helps prevent unauthorized access to S3 buckets. Encrypting and decrypting data at the S3 bucket level is transparent to users when accessing data.

## Response

Resource: aws_s3_bucket, aws_s3_bucket_server_side_encryption_configuration Ensure that the bucket is encrypted using either AES256 or a KMS key CloudFormation Resource: AWS::S3::Bucket Arguments: Properites.BucketEncryption resource "aws_s3_bucket_server_side_encryption_configuration" "example" { + bucket = aws_s3_bucket.example.bucket + + rule { + apply_server_side_encryption_by_default { + kms_master_key_id = aws_kms_key.mykey.arn + sse_algorithm = "AES256" + } + } + } --- Type: AWS::S3::Bucket Properties: ... + BucketEncryption: + ServerSideEncryptionConfiguration: + - ServerSideEncryptionByDefault: + SSEAlgorithm: AES256
