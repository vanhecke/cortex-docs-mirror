# Authorized Domain
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MONDAY_ACCOUNT
FID: 160002735
FType: Authorized Domain is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/authorized-domain

## Description

This setting allows the users with this specified email domain can join the account themselves without an invitation. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Profile icon' at the bottom left corner. Click on the 'Administration' option. Click on 'Security' from the left panel. Navigate to 'Email & Password' section under the Login tab. Navigate to the 'Authorized Domain'. Select checkbox for 'Enable the Authorized Domain option for the following domain:' setting. Enter the domain name in the text box next to the 'Enable the Authorized Domain option for the following domain setting' checkbox. Click on the 'Save changes' button.
