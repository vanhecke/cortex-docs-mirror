# Maximum Attempts To Enter A Password - Account Level

ID: posture/finding-rules-maximum-attempts-to-enter-a-password-account-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies the maximum number of attempts to enter a password before being locked out. Recommended Value: At most [ 10 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For 'Custom Password Policy - Account Level' alter the policy using ALTER PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-password-policy). Set PASSWORD_MAX_RETRIES as per the recommended value.
