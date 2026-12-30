# Automation Policy (Cortex-Automation-Policy)

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Amazon Web Services cloud onboarding > Amazon Web Services (AWS) provider permissions > Automations permissions > Automation Policy (Cortex-Automation-Policy)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/amazon-web-services-cloud-onboarding/amazon-web-services-aws-provider-permissions/automations/automation-policy-cortex-automation-policy
Products: cortex-xsiam
Summary: Review the Amazon Web Services (AWS) permissions that Cortex XSIAM requests for the Automation Policy (Cortex-Automation-Policy) in the Automations capability.
Part: 4 of 4
| Permission | Purpose |
| --- | --- |
| s3:PutBucketOwnershipControls | Define and enforces the ownership controls configuration for an S3 bucket. Cortex XSIAM uses this to enforce bucket ownership best practices through automated remediation, ensuring proper access control and preventing unintended cross-account access. This permission is invoked only as part of remediation workflows. |
| s3:PutBucketPolicy | Set or updates the bucket policy to block public access for remediation when the rule S3 Bucket Policy Public Access is triggered. Cortex XSIAM uses this for automated remediation to enforce secure access policies and prevent unauthorized public access to S3 data. This remediation action is invoked only when a specific security policy violation is detected. |
| s3:PutBucketPublicAccessBlock | Configure the public access block settings for remediation when the rule AWS S3 Bucket Public Access Block Disabled is triggered. Cortex XSIAM uses this to automatically block public access to sensitive S3 buckets, preventing unauthorized data exposure. This remediation action is invoked only when a specific security policy violation is detected. |
| s3:PutBucketVersioning | Enable versioning for remediation when the rule AWS S3 Bucket Versioning Disabled is triggered. Cortex XSIAM uses this to enforce data protection best practices through automated remediation, ensuring objects are versioned for recovery and audit purposes. This remediation action is invoked only when a specific security policy violation is detected. |
| s3:PutObject | Upload new objects or replaces existing objects within an S3 bucket. Cortex XSIAM uses this for automation workflows that need to store configuration files or artifacts during remediation processes. Objects are written only as part of controlled automation workflows. |
| secretsmanager:CreateSecret | Create a new secret in AWS Secrets Manager. Cortex XSIAM uses this for automation workflows that require secure credential storage as part of remediation or infrastructure management processes. Secrets are created with appropriate encryption and access controls. |
| secretsmanager:RotateSecret | Set up or initiates rotation for a secret in AWS Secrets Manager. Cortex XSIAM uses this for automated credential rotation as part of security hygiene workflows, ensuring secrets are regularly rotated to maintain security best practices. This remediation action helps prevent credential compromise from stale secrets. |
| secretsmanager:TagResource | Add tags to secrets or resources in AWS Secrets Manager. Cortex XSIAM uses this to apply security-related tags during automation workflows, enabling better resource tracking and compliance reporting. Tags help identify Cortex XSIAM-managed resources and support automated lifecycle management. |
| ssm:ListCommands | List Systems Manager command execution history. Cortex XSIAM uses this permission to track the status of automated remediation commands executed on managed instances. |
| ssm:ListInventoryEntries | List Systems Manager inventory entries for managed instances. Cortex XSIAM uses this permission to assess instance software inventory for compliance and vulnerability evaluation. |
| ssm:SendCommand | Execute a command on managed instances through Systems Manager. Cortex XSIAM uses this permission for automated remediation of instance-level security misconfigurations. This action is invoked only when a security policy violation is detected. |

***
