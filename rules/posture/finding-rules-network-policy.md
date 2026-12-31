# Network Policy
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160002013
FType: Network Policy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/network-policy

## Description

You can use network policies to control inbound access to the Snowflake service and internal stage. Recommended Value: Should not be equal to [ None ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. Go to the Worksheet tab. Create network policy using CREATE NETWORK POLICY query (https://docs.snowflake.com/en/sql-reference/sql/create-network-policy). Set network policy using ALTER ACCOUNT SET query (https://docs.snowflake.com/en/user-guide/admin-account-management#altering-parameters-for-your-account).
