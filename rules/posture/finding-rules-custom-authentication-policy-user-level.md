# Custom Authentication Policy - User Level

ID: posture/finding-rules-custom-authentication-policy-user-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Authentication policies provide you with control over how a client or user authenticates. Recommended Value: Should be equal to [ None ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Authentication Policy - User Level' list, get policy refrence list using POLICY_REFRENCE function (https://docs.snowflake.com/en/sql-reference/functions/policy_references) For each user in the policy refrence list unset the authentication policy using ALTER USER UNSET AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-user)
