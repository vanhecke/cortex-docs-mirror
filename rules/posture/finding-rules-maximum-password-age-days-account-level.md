# Maximum Password Age (Days) - Account Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160001999
FType: Maximum Password Age (Days) - Account Level is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-password-age-days-account-level

## Description

Specifies the maximum number of days before the password must be changed. Recommended Value: Should be in range of [ 1 ] to [ 90 ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For 'Custom Password Policy - Account Level' alter the policy using ALTER PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-password-policy). Set PASSWORD_MAX_AGE_DAYS as per the recommended value.
