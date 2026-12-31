# Minimum Password Age
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160000893
FType: Minimum Password Age is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-password-age-docusign-organization-caa016ae-4bf2-4977-8f30-e0e272ef35c7

## Description

This setting allows users to set the minimum number of days after a password is set before it can be changed. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Navigate to the 'Password Security'. Click on the 'Show Password Rules' button. Select 'Custom' from 'Password strength' dropdown list. Enter suggested values in the 'Minimum password age' text box. Click on the 'Save' button.
