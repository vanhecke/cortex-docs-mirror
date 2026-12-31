# User Account Lockout Time (Minutes) - User Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002004
FType: User Account Lockout Time (Minutes) - User Level is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-account-lockout-time-minutes-user-level

## Description

Specifies the number of minutes the user account will be locked after exhausting the designated number of password retries. Recommended Value: At least [ 90 ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Password Policy - User Level' alter the policy using ALTER PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-password-policy). Set PASSWORD_LOCKOUT_TIME_MINS as per the recommended value.
