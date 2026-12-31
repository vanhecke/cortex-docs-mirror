# Account lockout
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000753
FType: Account lockout is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/account-lockout

## Description

The setting allows configuring accounts to be locked out after the specified number of consecutive failed login attempts. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Choose an organization. Hover on 'Organization' from the left side panel. Click on 'Settings' under 'CONFIGURE'. Navigate to the 'Security' section. Select the 'Account lockout' checkbox. Enter the suggested value 'Lock accounts after' in the textbox. Click on the 'Save' button from the pop-up window at the bottom right corner.
