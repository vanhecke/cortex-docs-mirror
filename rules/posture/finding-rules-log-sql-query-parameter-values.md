# Log SQL Query Parameter Values
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002014
FType: Log SQL Query Parameter Values is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/log-sql-query-parameter-values

## Description

In Snowflake, CLIENT_ENABLE_LOG_INFO_STATEMENT_PARAMETERS is a session parameter that controls whether the SQL statement parameters are logged in the query history for a session. Specifically, when this parameter is set to TRUE, Snowflake will log the actual values of the parameters used in SQL queries. This can be useful for debugging or auditing purposes, but it can also pose a security risk if sensitive data is being passed as parameters, since those values will be visible in the query history. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set CLIENT_ENABLE_LOG_INFO_STATEMENT_PARAMETERS to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
