# Client Session Keep Alive

ID: posture/finding-rules-client-session-keep-alive
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Parameter that indicates whether to force a user to log in again after a period of inactivity in the session. If TRUE: Snowflake keeps the session active indefinitely as long as the connection is active, even if there is no activity from the user. If FALSE: The user must log in again after four hours of inactivity. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set CLIENT_SESSION_KEEP_ALIVE to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
