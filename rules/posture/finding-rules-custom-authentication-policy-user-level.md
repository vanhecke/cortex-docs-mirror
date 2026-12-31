# Custom Authentication Policy - User Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160001978
FType: Custom Authentication Policy - User Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/custom-authentication-policy-user-level

## Description

Authentication policies provide you with control over how a client or user authenticates. Recommended Value: Should be equal to [ None ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Authentication Policy - User Level' list, get policy refrence list using POLICY_REFRENCE function (https://docs.snowflake.com/en/sql-reference/functions/policy_references) For each user in the policy refrence list unset the authentication policy using ALTER USER UNSET AUTHENTICATION POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-user)
