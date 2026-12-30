# Custom Session Policy - Account Level

ID: posture/finding-rules-custom-session-policy-account-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A session policy defines the idle session timeout period in minutes. Administrators can optionally set different timeout values for the Snowflake web interface and other Snowflake clients. Recommended Value: Should not be equal to [ None ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Create custom session policy using CREATE SESSION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/create-session-policy). Set session policy at Account Level using ALTER ACCOUNT SET SESSION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-account).
