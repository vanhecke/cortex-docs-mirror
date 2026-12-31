# Minimum Password Characters
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002047
FType: Minimum Password Characters is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-password-characters-webex-organization-ade7d3d4-25fd-43ef-a506-e26b84a871f6

## Description

This setting is used to set the minimum password length. A password cannot be the same as an email address. Using more characters in a password requires an attacker to try numerous combinations to crack the password. Recommended Value: At least [ 8 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Authentication' section. Navigate to the 'Password policy' section. Enter the suggested value for 'Minimum character length' textbox.
