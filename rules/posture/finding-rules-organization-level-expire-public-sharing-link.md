# Organization level: Expire public sharing link
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001267
FType: Expire public sharing link is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-expire-public-sharing-link

## Description

To make publicly shared boards more secure, enable public link expiration. This means that any links to the board shared with visitors will stop working after a certain amount of time if the board hasn't been opened. This applies to all boards once public link expiration is turned on in the company settings. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Content' section. Toggle the 'Allow public sharing' option to enable it. Check the option 'Expire public sharing link' as per suggested value.
