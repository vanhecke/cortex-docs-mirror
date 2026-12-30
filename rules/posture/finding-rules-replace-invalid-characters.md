# Replace Invalid Characters

ID: posture/finding-rules-replace-invalid-characters
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Replace invalid UTF-8 characters found in Iceberg table external data files with the Unicode replacement character. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set REPLACE_INVALID_CHARACTERS to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
