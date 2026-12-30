# User Task Timeout Ms

ID: posture/finding-rules-user-task-timeout-ms
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies the time limit on a single run of the task before it times out (in milliseconds). Recommended Value: At most [ 900000 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set USER_TASK_TIMEOUT_MS to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
