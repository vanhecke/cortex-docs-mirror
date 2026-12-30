# MFA Should Be Required For SAML - Account Level

ID: posture/finding-rules-mfa-should-be-required-for-saml-account-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Prompts users for MFA, if they are enrolled in MFA, when authenticating with SAML2 security integrations. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For 'Custom Authentication Policy - Account Level' alter the policy using ALTER AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-authentication-policy) Make sure SAML is included in AUTHENTICATION_METHODS list. Set MFA_ENROLLMENT to REQUIRED
