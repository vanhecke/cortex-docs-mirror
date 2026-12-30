# Prevent Unload To Inline Url

ID: posture/finding-rules-prevent-unload-to-inline-url
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies whether to prevent ad hoc data unload operations to external cloud storage locations example - prevent copy into inline url (copy into s3://mybucket/path/f1). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set PREVENT_UNLOAD_TO_INLINE_URL to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
