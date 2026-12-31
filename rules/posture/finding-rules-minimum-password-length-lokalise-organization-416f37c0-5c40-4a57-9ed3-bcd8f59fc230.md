# Minimum password length
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: LOKALISE_ORGANIZATION
FID: 160001686
FType: Minimum Password Length is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-password-length-lokalise-organization-416f37c0-5c40-4a57-9ed3-bcd8f59fc230

## Description

This setting enforces a minimum password length and that a password cannot be the same as an email address. Recommended Value: At least [ 8 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' at the bottom left panel. Select the team. Click on 'Team settings' option. Click on 'Advanced Security' from the extended left panel. Navigate to the 'Secure password configuration' section. Select the checkbox next to 'Enable secure password configuration'. Select the suggested value for the 'Minimum password length' checkbox. Enter a suggested value in the 'Minimum password length' textbox. Click on the 'Save' button.
