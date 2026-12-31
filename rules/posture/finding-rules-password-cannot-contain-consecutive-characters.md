# Password cannot contain consecutive characters
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOOM_ACCOUNT
FID: 160002275
FType: Password cannot contain consecutive characters is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-cannot-contain-consecutive-characters

## Description

The password cannot include consecutive numbers or letters, either alphabetically or on the keyboard. Recommended Value: At least [ 4 ]

## Remediation

Remediation Instructions: From the profile page expand the 'Advanced' section of side navigation panel. Click 'Security' from the expanded section. Select the suggested value or greater from the 'Specify a password length' dropdown. Click the save button at the bottom of the section.
