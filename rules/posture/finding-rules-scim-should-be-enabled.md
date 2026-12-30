# SCIM Should Be Enabled

ID: posture/finding-rules-scim-should-be-enabled
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A SCIM security integration allows the automated management of user identities and groups (i.e. roles) by creating an interface between Snowflake and a third-party Identity Provider (IdP). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. If SCIM security integration exist, enable it using ALTER SECURITY INTEGRATION query (https://docs.snowflake.com/en/sql-reference/sql/alter-security-integration-scim). Else create and enable SCIM security integration using CREATE SECURITY INTEGRATION query (https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-scim).
