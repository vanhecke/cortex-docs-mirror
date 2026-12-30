# Enforce Network Rules For Internal Stages

ID: posture/finding-rules-enforce-network-rules-for-internal-stages
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies whether a network policy that uses network rules can restrict access to AWS internal stages. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set ENFORCE_NETWORK_RULES_FOR_INTERNAL_STAGES to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
