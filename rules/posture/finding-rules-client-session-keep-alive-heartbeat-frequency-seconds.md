# Client Session Keep Alive Heartbeat Frequency (Seconds)

ID: posture/finding-rules-client-session-keep-alive-heartbeat-frequency-seconds
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Heartbeat frequency in seconds for CLIENT_SESSION_KEEP_ALIVE. Recommended Value: Should be equal to [ 900 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set CLIENT_SESSION_KEEP_ALIVE_HEARTBEAT_FREQUENCY to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
