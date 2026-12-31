# Password Expiration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160000750
FType: Password expiration is misconfigured (SaaS Posture)
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-expiration-docusign-organization-5e7524de-63d3-4259-a683-e74415c564e3

## Description

This setting allows users to set an expiration date on passwords, forcing users to create a new password when it expires. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Navigate to the 'Password Security'. Click on the 'Show Password Rules' button. Select suggested values for 'Enable password expiration' checkbox. Enter the value for 'Days until password expires' text box. Click on the 'Save' button.
