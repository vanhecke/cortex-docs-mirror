# Disable public shared links after a specified time of link creation
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000741
FType: Public shared links after a specified time of link creation is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-public-shared-links-after-a-specified-time-of-link-creation

## Description

This setting determines whether only publicly shared links are disabled after the defined number of days. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Content & Sharing' under the navigation tab. Navigate to the 'Auto expiration' section. Select the suggested value for 'Disable public shared links after a specified time of link creation' checkbox. Enter the number of days in textbox. Click on the 'Save' button.
