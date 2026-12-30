# Enable Unhandled Exceptions Reporting

ID: posture/finding-rules-enable-unhandled-exceptions-reporting
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enables reporting of unhandled exceptions thrown by UDFs and procedures. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set ENABLE_UNHANDLED_EXCEPTIONS_REPORTING to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
