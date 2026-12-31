# Idle Session Timeout For Snowflake Clients (Minutes) - Account Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002009
FType: Client idle session timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-session-timeout-for-snowflake-clients-minutes-account-level

## Description

For Snowflake clients and programmatic clients, the number of minutes in which a session can be idle before users must authenticate to Snowflake again. Recommended Value: At most [ 15 ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For 'Custom Session Policy - Account Level' alter the policy using ALTER SESSION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-session-policy). Set SESSION_IDLE_TIMEOUT_MINS as per the recommended value.
