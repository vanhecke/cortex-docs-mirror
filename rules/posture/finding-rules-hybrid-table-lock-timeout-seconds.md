# Hybrid Table Lock Timeout (Seconds)
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002030
FType: Hybrid Table Lock Timeout (Seconds) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hybrid-table-lock-timeout-seconds

## Description

Number of seconds to wait while trying to acquire locks, before timing out and,aborting the statement. A value of 0 turns off lock waiting i.e. the statement. must acquire the lock immediately or abort. Recommended Value: Should be equal to [ 900 ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Set HYBRID_TABLE_LOCK_TIMEOUT to recommended value using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account)
