# Enable UnRedacted Query Syntax Error
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002026
FType: UnRedacted Query Syntax Error is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-unredacted-query-syntax-error

## Description

Enable View Malformed SQL Text feature when parse error occurs. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set ENABLE_UNREDACTED_QUERY_SYNTAX_ERROR to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
