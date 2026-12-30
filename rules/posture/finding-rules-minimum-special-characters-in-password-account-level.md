# Minimum Special Characters In Password - Account Level

ID: posture/finding-rules-minimum-special-characters-in-password-account-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies the minimum number of special characters the password must contain. Recommended Value: At least [ 1 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For 'Custom Password Policy - Account Level' alter the policy using ALTER PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-password-policy). Set PASSWORD_MIN_SPECIAL_CHARS as per the recommended value.
