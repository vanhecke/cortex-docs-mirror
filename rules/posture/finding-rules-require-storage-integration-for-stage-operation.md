# Require Storage Integration For Stage Operation

ID: posture/finding-rules-require-storage-integration-for-stage-operation
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies whether to require using a named external stage that references a storage integration object as cloud credentials when loading data from or unloading data to a private cloud storage location. If true, only credential-less stages are allowed to be used. Can be set by the customer. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set REQUIRE_STORAGE_INTEGRATION_FOR_STAGE_OPERATION to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
