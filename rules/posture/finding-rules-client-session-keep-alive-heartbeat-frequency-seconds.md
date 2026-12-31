# Client Session Keep Alive Heartbeat Frequency (Seconds)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002021
FType: Client Session Keep Alive Heartbeat Frequency (Seconds) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/client-session-keep-alive-heartbeat-frequency-seconds

## Description

Heartbeat frequency in seconds for CLIENT_SESSION_KEEP_ALIVE. Recommended Value: Should be equal to [ 900 ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set CLIENT_SESSION_KEEP_ALIVE_HEARTBEAT_FREQUENCY to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
