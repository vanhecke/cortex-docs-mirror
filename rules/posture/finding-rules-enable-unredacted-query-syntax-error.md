# Enable UnRedacted Query Syntax Error

ID: posture/finding-rules-enable-unredacted-query-syntax-error
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable View Malformed SQL Text feature when parse error occurs. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set ENABLE_UNREDACTED_QUERY_SYNTAX_ERROR to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
