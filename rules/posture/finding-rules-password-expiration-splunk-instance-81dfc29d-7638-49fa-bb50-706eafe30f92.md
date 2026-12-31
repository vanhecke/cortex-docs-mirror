# Password Expiration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160000750
FType: Password expiration is misconfigured (SaaS Posture)
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-expiration-splunk-instance-81dfc29d-7638-49fa-bb50-706eafe30f92

## Description

This setting is used to set password expiry. When the password expires, the system will prompt a user to change the password upon the next login. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Expiration' section, select the suggested option. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
