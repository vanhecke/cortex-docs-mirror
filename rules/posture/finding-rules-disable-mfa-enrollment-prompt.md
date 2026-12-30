# Disable Mfa Enrollment Prompt

ID: posture/finding-rules-disable-mfa-enrollment-prompt
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When true, users with a local password who are unenrolled with multifactor authentication (MFA) will not receive a dismissable prompt at login to enroll in MFA. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set DISABLE_MFA_ENROLLMENT_PROMPT to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
