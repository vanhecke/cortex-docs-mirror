# Enable Identifier First Login

ID: posture/finding-rules-enable-identifier-first-login
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifier First Flow support, Determines the login flow for users. When enabled, Snowflake prompts users for their username or email address before presenting authentication methods. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set ENABLE_IDENTIFIER_FIRST_LOGIN to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
