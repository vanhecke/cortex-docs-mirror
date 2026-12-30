# Enable Internal Stages Privatelink

ID: posture/finding-rules-enable-internal-stages-privatelink
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enables privatelink access to Snowflake internal stages. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set ENABLE_INTERNAL_STAGES_PRIVATELINK to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
