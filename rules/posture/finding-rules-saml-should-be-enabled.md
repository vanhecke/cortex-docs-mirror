# SAML Should Be Enabled

ID: posture/finding-rules-saml-should-be-enabled
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

A SAML2 security integration provides single sign-on (SSO) workflows by creating an interface between Snowflake and a third-party Identity Provider (IdP). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log in to your Snowflake account via the Web UI. If SAML2 security integration exist, enable it using ALTER SECURITY INTEGRATION query (https://docs.snowflake.com/en/sql-reference/sql/alter-security-integration-saml2). Else create and enable SAML2 security integration using CREATE SECURITY INTEGRATION query (https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-saml2).
