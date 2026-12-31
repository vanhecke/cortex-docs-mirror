# Custom Password Policy - Account Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160001985
FType: Custom Password Policy - Account Level is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-password-policy-account-level

## Description

A password policy specifies the requirements that must be met to create and reset a password to authenticate to Snowflake. Recommended Value: Should not be equal to [ None ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Create custom password policy using CREATE PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/create-password-policy). Set password policy at Account Level using ALTER ACCOUNT SET PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-account).
