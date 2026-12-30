# Custom Authentication Policy - Account Level

ID: posture/finding-rules-custom-authentication-policy-account-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Authentication policies provide you with control over how a client or user authenticates. Recommended Value: Should not be equal to [ None ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Create custom authentication policy using CREATE AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/create-authentication-policy) Set authentication policy at Account Level using ALTER ACCOUNT SET AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-account)
