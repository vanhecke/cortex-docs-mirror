# Custom Password Policy - Account Level

ID: posture/finding-rules-custom-password-policy-account-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A password policy specifies the requirements that must be met to create and reset a password to authenticate to Snowflake. Recommended Value: Should not be equal to [ None ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Create custom password policy using CREATE PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/create-password-policy). Set password policy at Account Level using ALTER ACCOUNT SET PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-account).
