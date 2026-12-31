# Enable Admins to Set Passwords
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZENDESK_INSTANCE
FID: 160002250
FType: Admins to Set Passwords is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-admins-to-set-passwords

## Description

Allows administrators to set passwords for users or only trigger password resets. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to your Zendesk instance as an admin. Open Admin Center → Account → Security → Advanced → Passwords. Locate the setting 'Allow admins to set passwords'. Uncheck the box to disable password assignment by admins. Click Save to apply changes.
