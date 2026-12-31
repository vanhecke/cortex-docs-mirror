# Organization level: Allow users to mark devices as trusted
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001274
FType: Allow users to mark devices as trusted is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-allow-users-to-mark-devices-as-trusted

## Description

When enabled, your 2FA users will be shown a checkbox which allows them to skip 2FA each time they sign in on that device for the next X days, where 'X' is the time frame set by the administrator. You can allow user devices to be trusted for 7 to 90 days. By default, trusting 2FA devices is enabled, though you can disable the feature in your Admin console. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Authentication' section under Security settings. Scroll down to the 'Two-factor authentication (2FA)' section. Toggle the 'Require two-factor authentication when signing in' option to enable it. Check the 'Allow users to mark devices as trusted' option as per the suggested value.
