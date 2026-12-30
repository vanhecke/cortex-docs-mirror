# Maximum Password Age (Days) - User Level

ID: posture/finding-rules-maximum-password-age-days-user-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies the maximum number of days before the password must be changed. Recommended Value: Should be in range of [ 1 ] to [ 90 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Password Policy - User Level' alter the policy using ALTER PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-password-policy). Set PASSWORD_MAX_AGE_DAYS as per the recommended value.
