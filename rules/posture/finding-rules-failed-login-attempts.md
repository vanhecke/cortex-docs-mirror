# Failed Login Attempts
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002059
FType: Account lockout after failed login attempts is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/failed-login-attempts

## Description

The setting is used to set failed login attempts. It specifies how many failed login attempts a user can make before they are locked out. Recommended Value: At most [ 10 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Lockout Section', enter the suggested value for the 'Failed Login Attempts' field. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
