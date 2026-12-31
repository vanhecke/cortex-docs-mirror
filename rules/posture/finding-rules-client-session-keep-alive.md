# Client Session Keep Alive
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002020
FType: Client Session Keep Alive is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/client-session-keep-alive

## Description

Parameter that indicates whether to force a user to log in again after a period of inactivity in the session. If TRUE: Snowflake keeps the session active indefinitely as long as the connection is active, even if there is no activity from the user. If FALSE: The user must log in again after four hours of inactivity. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set CLIENT_SESSION_KEEP_ALIVE to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
