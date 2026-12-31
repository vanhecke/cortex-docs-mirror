# Maximum Attempts To Enter A Password - User Level
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002002
FType: Maximum Attempts To Enter A Password - User Level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/maximum-attempts-to-enter-a-password-user-level

## Description

Specifies the maximum number of attempts to enter a password before being locked out. Recommended Value: At most [ 10 ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. For each policy in 'Custom Password Policy - User Level' alter the policy using ALTER PASSWORD POLICY query (https://docs.snowflake.com/en/sql-reference/sql/alter-password-policy). Set PASSWORD_MAX_RETRIES as per the recommended value.
