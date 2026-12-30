# Data Retention Time In Days

ID: posture/finding-rules-data-retention-time-in-days
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Number of days to retain the old version of deleted/updated data. Recommended Value: At most [ 90 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set DATA_RETENTION_TIME_IN_DAYS to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
