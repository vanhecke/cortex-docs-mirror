# MFA Should Be Required For Password - User Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160001984
FType: MFA Should Be Required For Password - User Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/mfa-should-be-required-for-password-user-level

## Description

Prompts users for MFA, if they are enrolled in MFA, when authenticating with username and password. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Authentication Policy - User Level' alter the policy using ALTER AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-authentication-policy) Make sure PASSWORD is included in AUTHENTICATION_METHODS list. Set MFA_ENROLLMENT to either REQUIRED or REQUIRED_PASSWORD_ONLY
