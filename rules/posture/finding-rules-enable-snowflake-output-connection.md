# Enable Snowflake output connection
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000187
FType: Snowflake output connection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-snowflake-output-connection

## Description

Create a remote connection using the Snowflake output connector to write data from CRM Analytics to a Snowflake table. Then, use Sync Out to push raw data from CRM Analytics to Snowflake, or a Data Prep recipe output node to push transformed data. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Analytics, select Analytics, and then Settings. Set 'Enable Snowflake output connection' to the suggested value. Click Save.
