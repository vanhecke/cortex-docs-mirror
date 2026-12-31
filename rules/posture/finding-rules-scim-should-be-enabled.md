# SCIM Should Be Enabled
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160001976
FType: SCIM Should Be is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/scim-should-be-enabled

## Description

A SCIM security integration allows the automated management of user identities and groups (i.e. roles) by creating an interface between Snowflake and a third-party Identity Provider (IdP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. If SCIM security integration exist, enable it using ALTER SECURITY INTEGRATION query (https://docs.snowflake.com/en/sql-reference/sql/alter-security-integration-scim). Else create and enable SCIM security integration using CREATE SECURITY INTEGRATION query (https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-scim).
