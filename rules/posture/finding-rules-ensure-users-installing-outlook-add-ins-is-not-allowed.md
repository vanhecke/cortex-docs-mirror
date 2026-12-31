# Ensure users installing Outlook add-ins is not allowed
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000321
FType: Ensure users installing Outlook add-ins is not allowed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-users-installing-outlook-add-ins-is-not-allowed

## Description

Ensure users installing Outlook add-ins is not allowed, Improves security by preventing users from installing potentially malicious Outlook add-ins. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To prohibit users installing Outlook add-ins: Navigate to Exchange admin center https://admin.exchange.microsoft.com. Click to expand Roles select User roles. Select Default Role Assignment Policy. In the properties pane on the right click on Manage permissions. Under Other roles uncheck My Custom Apps, My Marketplace Apps and My ReadWriteMailboxApps. Click Save changes. Note - This security control will take into account only the default policy. It is suggested to set the above for all the policies.
