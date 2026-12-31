# SAML Should Be Enabled
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160003097
FType: SSO is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/saml-should-be-enabled

## Description

A SAML2 security integration provides single sign-on (SSO) workflows by creating an interface between Snowflake and a third-party Identity Provider (IdP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. If SAML2 security integration exist, enable it using ALTER SECURITY INTEGRATION query (https://docs.snowflake.com/en/sql-reference/sql/alter-security-integration-saml2). Else create and enable SAML2 security integration using CREATE SECURITY INTEGRATION query (https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-saml2).
