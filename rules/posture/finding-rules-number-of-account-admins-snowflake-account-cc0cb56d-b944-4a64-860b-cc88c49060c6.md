# Number of Account Admins
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SNOWFLAKE_ACCOUNT
FID: 160001231
FType: Number of Account Admins is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-account-admins-snowflake-account-cc0cb56d-b944-4a64-860b-cc88c49060c6

## Description

This setting lets the user view/manage the account admins in the application. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Log in to your Snowflake account via the Web UI. In the left-hand navigation pane, click on Admin > Users. This will display the list of users in your Snowflake account. Navigate and click on 'Users & Roles'. Manage role as per suggested value.
