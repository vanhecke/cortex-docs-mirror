# Allow users to create public links
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WRIKE_ACCOUNT
FID: 160002925
FType: Allow users to create public links is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-users-to-create-public-links

## Description

This setting allows the generation of links to share calendar layers with non-wrike users. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the top right corner. Click on 'Settings'. Click on 'Security' from the left panel. Navigate to the 'External sharing policy' section. Select the checkbox as suggested for 'Allow users to create public links' under 'Calendars'. Click on 'Save changes' button.
