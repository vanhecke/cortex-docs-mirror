# Multi-factor authentication via Databricks

ID: posture/finding-rules-multi-factor-authentication-via-databricks
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

MFA using Databricks can only be enabled when single sign-on is No configured. There are three options for configuring MFA using Databricks:Recommended (default): All the users in this account are recommended to configure MFA on login. Users can choose to skip MFA registration and the MFA recommendation will be snoozed for 2 weeks. Required: MFA is required for all Databricks users. Users must configure MFA upon login in order to authenticate to Databricks. Disabled: MFA is disabled for the account. MFA canNo be disabled if a one-time passcode is an enabled sign-in option. If single sign-on is enabled, Databricks MFA is disabled by default and canNo be updated. When single sign-on is enabled, Databricks recommends configuring MFA using your organization's identity provider. Recommended Value: Should be equal to [ REQUIRED ]

## Response

Remediation Instructions: Login to Databricks Administration. In the sidebar, click on Settings. Click the Authentication tab. Next to Multi-factor authentication, click Register sign-in method.
