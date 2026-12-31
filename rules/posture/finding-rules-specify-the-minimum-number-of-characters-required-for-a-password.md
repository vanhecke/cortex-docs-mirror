# Specify the minimum number of characters required for a password
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002849
FType: Specify the minimum number of characters required for a password is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/specify-the-minimum-number-of-characters-required-for-a-password

## Description

The setting allows setting the minimum number of characters required in a password. Recommended Value: At least [ 8 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Settings'. Click on 'Password complexity' under the 'Administrator' section. Select the 'Company administrators are restricted to creating passwords of a specified minimum complexity' from the options. Enter the 'minimum number of characters required for a password' in the textbox. Click on the 'Submit' button.
