# Password expiration
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000750
FType: Password expiration is misconfigured (SaaS Posture)
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-expiration-cisco-meraki-organization-80b15620-d56a-4864-901f-df9b89b978be

## Description

Enforces the user to change the password once the timer expire. expiration is set in days. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Log into the application. Choose an organization. Hover on 'Organization' from the left side panel. Click on 'Settings' under 'CONFIGURE'. Navigate to the 'Security' section. Select the 'Password expiration' checkbox. Enter suggested value in the 'Force users to change their password every' textbox. Click on the 'Save' button from the pop-up window at the bottom right corner.
