# Custom Password Policy - User Level

ID: posture/finding-rules-custom-password-policy-user-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A password policy specifies the requirements that must be met to create and reset a password to authenticate to Snowflake. Recommended Value: Should be equal to [ None ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Password Policy - User Level' list, get policy reference list using POLICY_REFERENCES function (https://docs.snowflake.com/en/sql-reference/functions/policy_references). For each user in the policy reference list unset the password policy using ALTER USER UNSET PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-user).
