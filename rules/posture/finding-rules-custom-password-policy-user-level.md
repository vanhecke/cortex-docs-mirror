# Custom Password Policy - User Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160001986
FType: Custom Password Policy - User Level is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-password-policy-user-level

## Description

A password policy specifies the requirements that must be met to create and reset a password to authenticate to Snowflake. Recommended Value: Should be equal to [ None ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Password Policy - User Level' list, get policy reference list using POLICY_REFERENCES function (https://docs.snowflake.com/en/sql-reference/functions/policy_references). For each user in the policy reference list unset the password policy using ALTER USER UNSET PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-user).
