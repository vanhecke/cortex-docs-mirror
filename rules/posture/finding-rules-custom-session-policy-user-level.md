# Custom Session Policy - User Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002008
FType: Custom Session Policy - User Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-session-policy-user-level

## Description

A session policy defines the idle session timeout period in minutes. Administrators can optionally set different timeout values for the Snowflake web interface and other Snowflake clients. Recommended Value: Should be equal to [ None ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Session Policy - User Level' list, get policy reference list using POLICY_REFERENCES function (https://docs.snowflake.com/en/sql-reference/functions/policy_references). For each user in the policy reference list unset the session policy using ALTER USER UNSET SESSION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-user).
