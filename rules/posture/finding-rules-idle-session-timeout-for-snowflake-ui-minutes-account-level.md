# Idle Session Timeout For Snowflake UI (Minutes) - Account Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002011
FType: Idle Session Timeout For Snowflake UI (Minutes) - Account Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-session-timeout-for-snowflake-ui-minutes-account-level

## Description

For Snowsight, the number of minutes in which a session can be idle before a user must authenticate to Snowflake again. Recommended Value: At most [ 15 ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For 'Custom Session Policy - Account Level' alter the policy using ALTER SESSION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-session-policy). Set SESSION_UI_IDLE_TIMEOUT_MINS as per the recommended value.
