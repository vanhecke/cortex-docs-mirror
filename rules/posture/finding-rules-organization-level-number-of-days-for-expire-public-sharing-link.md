# Organization level: Number of days for expire public sharing link
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001249
FType: Number of days for expire public sharing link is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-number-of-days-for-expire-public-sharing-link

## Description

This setting allows you to set the number of days before inactive links expire. Recommended Value: Should be equal to [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Click on your 'Profile icon' in the top-right corner. Select 'Admin console' from the dropdown menu. In the Admin console, click on 'Security' in the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Allow public sharing' section. Toggle to enable the 'Allow public sharing' option and check the option expire public sharing link Set the number of days to as per the suggested value for expire links.
