# Require Storage Integration For Stage Creation

ID: posture/finding-rules-require-storage-integration-for-stage-creation
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies whether to require a storage integration object as cloud credentials when creating a named external stage (using CREATE STAGE) to access a private cloud storage location. If true, only credential-less stage creations are allowed. Can be set by the customer. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set REQUIRE_STORAGE_INTEGRATION_FOR_STAGE_CREATION to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
