# Team Level: Restrict domains for allow sharing with guests
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001252
FType: Restrict domains for allow sharing with guests is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/team-level-restrict-domains-for-allow-sharing-with-guests

## Description

This setting allow sharing with guests outside restricted domains. They will only have access to the content shared directly with them. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. Click on the 'Teams' menu from the left panel. Click on the team name and the expand the right sidebar panel. Navigate to the 'Settings' tab section. Enter the domain name in text box & click on 'Add' button. Toggle the button for 'Restrict allowed domains' as per the suggested value. Uncheck the checkbox for allowing the sharing with guests.
