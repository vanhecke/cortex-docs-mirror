# Idle Session Timeout For Snowflake Clients (Minutes) - User Level

ID: posture/finding-rules-idle-session-timeout-for-snowflake-clients-minutes-user-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

For Snowflake clients and programmatic clients, the number of minutes in which a session can be idle before users must authenticate to Snowflake again. Recommended Value: At most [ 15 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Session Policy - User Level' alter the policy using ALTER SESSION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-session-policy). Set SESSION_IDLE_TIMEOUT_MINS as per the recommended value.
