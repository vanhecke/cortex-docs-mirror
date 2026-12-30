# Minimum Password Age (Days) - Account Level

ID: posture/finding-rules-minimum-password-age-days-account-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies the number of days the user must wait before a recently changed password can be changed again. Recommended Value: At least [ 1 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For 'Custom Password Policy - Account Level' alter the policy using ALTER PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-password-policy). Set PASSWORD_MIN_AGE_DAYS as per the recommended value.
