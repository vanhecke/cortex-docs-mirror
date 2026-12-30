# MFA Should Be Required For Password - User Level

ID: posture/finding-rules-mfa-should-be-required-for-password-user-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prompts users for MFA, if they are enrolled in MFA, when authenticating with username and password. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Authentication Policy - User Level' alter the policy using ALTER AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-authentication-policy) Make sure PASSWORD is included in AUTHENTICATION_METHODS list. Set MFA_ENROLLMENT to either REQUIRED or REQUIRED_PASSWORD_ONLY
