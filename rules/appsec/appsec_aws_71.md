# AWS Redshift database does not have audit logging enabled misconfiguration detected in code

ID: appsec/appsec_aws_71
Severity: Low
Tags: cortex-cloud, appsec

Amazon Redshift logs information about connections and user activities in your database. These logs help you to monitor the database for security and troubleshooting purposes, a process often referred to as database auditing. The logs are stored in Amazon S3 buckets. These provide convenient access with data security features for users who are responsible for monitoring activities in the database. Enabling S3 bucket logging on Redshift databases allows you to capture all events which may affect the database, this is useful in security and incident response workflows.

## Response

Resource: AWS::Redshift::Cluster Arguments: Properties.BucketName Type: "AWS::Redshift::Cluster" Properties: ... + LoggingProperties: + BucketName: "your_bucket"
