# Enable Identifier First Login
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002023
FType: Identifier First Login is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-identifier-first-login

## Description

Identifier First Flow support, Determines the login flow for users. When enabled, Snowflake prompts users for their username or email address before presenting authentication methods. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set ENABLE_IDENTIFIER_FIRST_LOGIN to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
