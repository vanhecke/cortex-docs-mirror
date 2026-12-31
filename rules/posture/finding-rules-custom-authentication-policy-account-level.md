# Custom Authentication Policy - Account Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160001977
FType: Custom Authentication Policy - Account Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-authentication-policy-account-level

## Description

Authentication policies provide you with control over how a client or user authenticates. Recommended Value: Should not be equal to [ None ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Create custom authentication policy using CREATE AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/create-authentication-policy) Set authentication policy at Account Level using ALTER ACCOUNT SET AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-account)
