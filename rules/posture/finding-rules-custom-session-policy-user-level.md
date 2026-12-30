# Custom Session Policy - User Level

ID: posture/finding-rules-custom-session-policy-user-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A session policy defines the idle session timeout period in minutes. Administrators can optionally set different timeout values for the Snowflake web interface and other Snowflake clients. Recommended Value: Should be equal to [ None ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Session Policy - User Level' list, get policy reference list using POLICY_REFERENCES function (https://docs.snowflake.com/en/sql-reference/functions/policy_references). For each user in the policy reference list unset the session policy using ALTER USER UNSET SESSION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-user).
