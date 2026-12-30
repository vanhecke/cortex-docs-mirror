# Minimum Uppercase Characters In Password - Account Level

ID: posture/finding-rules-minimum-uppercase-characters-in-password-account-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies the minimum number of uppercase characters the password must contain. Recommended Value: At least [ 1 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For 'Custom Password Policy - Account Level' alter the policy using ALTER PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-password-policy). Set PASSWORD_MIN_UPPER_CASE_CHARS as per the recommended value.
