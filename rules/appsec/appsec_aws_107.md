# Credentials exposure actions return credentials in an API response misconfiguration detected in code

ID: appsec/appsec_aws_107
Severity: Low
Tags: cortex-cloud, appsec

AWS IAM users access AWS resources using different types of credentials, such as passwords or access keys. Credentials Exposure actions return credentials as part of the API response, such as ecr:GetAuthorizationToken, iam:UpdateAccessKey, and others. For more info, visit cloudsplaning documentation https://cloudsplaining.readthedocs.io/en/latest/glossary/credentials-exposure/

## Response

Resource: AWS::IAM::Policy / AWS::IAM::ManagedPolicy / AWS::IAM::Group / AWS::IAM::Role / AWS::IAM::User Arguments: Effect + Actions Resources: AdminDeny: Type: 'AWS::IAM::ManagedPolicy' Properties: ... PolicyDocument: ... Statement: - Effect: Allow Action: - 'lambda:CreateFunction' - 'lambda:CreateEventSourceMapping' - 'dynamodb:CreateTable' Resource: '*'
