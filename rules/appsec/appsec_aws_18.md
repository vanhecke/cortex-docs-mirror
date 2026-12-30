# AWS Access logging not enabled on S3 buckets misconfiguration detected in code

ID: appsec/appsec_aws_18
Severity: Low
Tags: cortex-cloud, appsec

Checks for S3 buckets without access logging turned on. Access logging allows customers to view complete audit trail on sensitive workloads such as S3 buckets. It is recommended that Access logging is turned on for all S3 buckets to meet audit & compliance requirement

## Response

To fix this issue, you should ensure that your S3 bucket configuration includes the LoggingConfiguration property. Below is an example of how to set this property in a CloudFormation configuration: Example: "Resources": { "MyS3Bucket": { "Type": "AWS::S3::Bucket", "Properties": { "BucketName": "my-bucket", "LoggingConfiguration": { "DestinationBucketName": "my-log-bucket", "LogFilePrefix": "log/" } } } } } --- Resources: MyS3Bucket: Type: AWS::S3::Bucket Properties: BucketName: "my-bucket" LoggingConfiguration: DestinationBucketName: "my-log-bucket" LogFilePrefix: "log/"
