# SAML Authentication Should Be Allowed - User Level

ID: posture/finding-rules-saml-authentication-should-be-allowed-user-level
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Allows SAML2 security integrations. If SAML is present, an SSO login option appears. If SAML is not present, an SSO login option does not appear. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Authentication Policy - User Level' alter the policy using ALTER AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-authentication-policy) Add SAML in the AUTHENTICATION_METHODS list.
