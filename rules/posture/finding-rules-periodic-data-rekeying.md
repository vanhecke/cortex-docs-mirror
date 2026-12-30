# Periodic Data Rekeying

ID: posture/finding-rules-periodic-data-rekeying
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This parameter only applies to Enterprise Edition (or higher), If true, Snowflake will re-encrypt data that was encrypted more than a year ago. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set PERIODIC_DATA_REKEYING to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
