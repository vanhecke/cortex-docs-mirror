# Network Policy

ID: posture/finding-rules-network-policy
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

You can use network policies to control inbound access to the Snowflake service and internal stage. Recommended Value: Should not be equal to [ None ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Create network policy using CREATE NETWORK POLICY query (https://docs.snowflake.com/en/sql-reference/sql/create-network-policy). Set network policy using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account).
