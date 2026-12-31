# Password History - Account Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002005
FType: Password History - Account Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-history-account-level

## Description

Specifies the number of the most recent passwords that Snowflake stores. These stored passwords cannot be repeated when a user updates their password value. Recommended Value: At least [ 10 ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For 'Custom Password Policy - Account Level' alter the policy using ALTER PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-password-policy). Set PASSWORD_HISTORY as per the recommended value.
