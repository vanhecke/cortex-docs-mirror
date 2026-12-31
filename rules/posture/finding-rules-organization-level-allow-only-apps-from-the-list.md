# Organization level: Allow only apps from the list
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001277
FType: Allow only apps from the list is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-allow-only-apps-from-the-list

## Description

Company Admins can restrict user app management to allow only certain apps to be added by their teams. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Apps and integrations' from the left-hand menu. Navigate to the 'Apps' section under Apps and integrations. Navigate to the 'Manage apps' section. Toggle the 'Allow only apps from the list below' option as per the suggested value.
