# MFA Should Be Required For SAML - User Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160001982
FType: MFA Should Be Required For SAML - User Level is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mfa-should-be-required-for-saml-user-level

## Description

Prompts users for MFA, if they are enrolled in MFA, when authenticating with SAML2 security integrations. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Authentication Policy - User Level' alter the policy using ALTER AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-authentication-policy) Make sure SAML is included in AUTHENTICATION_METHODS list. Set MFA_ENROLLMENT to REQUIRED
