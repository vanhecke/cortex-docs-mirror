# Two-factor authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160002738
FType: Two-Factor Authentication is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/two-factor-authentication-cisco-meraki-organization-7abc0634-ac49-4302-a4bf-4f586b3aacd9

## Description

This setting enforces two-factor authentication (2FA) for all members of the organization during login to the dashboard. This will add an extra layer of security to the user's account. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Choose an organization. Hover on 'Organization' from the left side panel. Click on 'Settings' under 'CONFIGURE'. Navigate to the 'Security' section. Select the suggested value of the 'Two-factor authentication' checkbox. Click on the 'Save' button from the pop-up window at the bottom right corner.
