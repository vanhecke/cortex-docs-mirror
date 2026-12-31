# Custom Session Policy - Account Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002007
FType: Custom Session Policy - Account Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-session-policy-account-level

## Description

A session policy defines the idle session timeout period in minutes. Administrators can optionally set different timeout values for the Snowflake web interface and other Snowflake clients. Recommended Value: Should not be equal to [ None ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Create custom session policy using CREATE SESSION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/create-session-policy). Set session policy at Account Level using ALTER ACCOUNT SET SESSION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-account).
