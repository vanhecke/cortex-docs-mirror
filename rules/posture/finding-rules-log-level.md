# Log Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002032
FType: Log Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/log-level

## Description

LOG_LEVEL to use when filtering events. Recommended Value: Should be equal to [ DEBUG ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set LOG_LEVEL to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
