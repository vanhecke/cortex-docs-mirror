# Prevent Unload to Internal Stages

ID: posture/finding-rules-prevent-unload-to-internal-stages
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies whether to prevent data unload operations to internal (Snowflake) stages using COPY INTO statements. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set PREVENT_UNLOAD_TO_INTERNAL_STAGES to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
