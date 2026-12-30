# AWS S3 bucket Object not encrypted using Customer Managed Key misconfiguration detected in code

ID: appsec/appsec_aws_186
Severity: Low
Tags: cortex-cloud, appsec

This is a simple check to ensure that the S3 bucket Object is using AWS key management - KMS to encrypt its contents. To resolve add the ARN of your KMS or link on creation of the object.

## Response

Resource: aws_s3_bucket_object Attribute: kms_key_id - (Optional) Specifies the AWS KMS Key ARN to use for object encryption. This value is a fully qualified ARN of the KMS Key. resource "aws_s3_bucket_object" "object" { bucket = "your_bucket_name" key = "new_object_key" source = "path/to/file" + kms_key_id = "ckv_kms" # The filemd5() function is available in Terraform 0.11.12 and later # For Terraform 0.11.11 and earlier, use the md5() function and the file() function: # etag = "${md5(file("path/to/file"))}" etag = filemd5("path/to/file") }
