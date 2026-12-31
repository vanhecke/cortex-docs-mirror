# Password Expiry Time (Days)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: QUALTRICS_ORGANIZATION
FID: 160001685
FType: Password Expiry Time (Days) is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-expiry-time-days

## Description

This setting gives a period when all the organization user's account passwords will be expired and after the specified period, it will prompt the user to create a new password. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Main menu' icon from the top left corner. Click on the 'Admin' option. Click on the 'Organization Setting' tab. Click on the 'Security' option from the left panel. Navigate to 'Expiry time(days)' under 'Password creation' section. Enter the suggested value in textbox against 'Expiry time (days)'. Click on 'Apply' at the bottom of the page.
