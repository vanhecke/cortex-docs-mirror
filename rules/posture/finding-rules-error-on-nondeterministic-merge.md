# Error On NonDeterministic Merge

ID: posture/finding-rules-error-on-nondeterministic-merge
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

raise an error when attempting to merge-update a row that joins many rows. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set ERROR_ON_NONDETERMINISTIC_MERGE to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
