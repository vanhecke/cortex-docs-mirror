# Organization level: Allow sharing with guests
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001261
FType: Allow sharing with guests is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-allow-sharing-with-guests

## Description

This setting Allow sharing with guests outside of the domains. They will only have access to the content shared directly with them. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Scroll down to the 'Sharing' section under Security settings. Navigate to the 'Restrict Domains for Sharing' section. Enter the domains you want to allow for sharing, separating multiple domains with commas (e.g., example.com, anotherdomain.com). Toggle the 'Restrict domains for sharing' option to enable it. Uncheck the option for 'Allow sharing with guests' as per the suggested value.
