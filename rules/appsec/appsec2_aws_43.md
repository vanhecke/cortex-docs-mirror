# AWS S3 buckets are accessible to any authenticated user misconfiguration detected in code

ID: appsec/appsec2_aws_43
Severity: Medium
Tags: cortex-cloud, appsec

This rule identifies S3 buckets accessible to any authenticated AWS users. Amazon S3 allows customer to store and retrieve any type of content from anywhere in the web. Often, customers have legitimate reasons to expose the S3 bucket to public, for example to host website content. However, these buckets often contain highly sensitive enterprise data which if left accessible to anyone with valid AWS credentials, may result in sensitive data leaks.
