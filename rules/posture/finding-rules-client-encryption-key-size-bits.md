# Client Encryption Key Size (Bits)

ID: posture/finding-rules-client-encryption-key-size-bits
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Specifies the AES encryption key size, in bits, used by Snowflake to encrypt/decrypt files stored on internal stages (for loading/unloading data) when you use the SNOWFLAKE_FULL encryption type. Client-side encryption key size in bits. Either 128 or 256. Recommended Value: Should be equal to [ 256 ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set CLIENT_ENCRYPTION_KEY_SIZE to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
