# Used passwords
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_MERAKI_ORGANIZATION
FID: 160000751
FType: Used passwords is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/used-passwords

## Description

Restricts users from reusing the last used password. i.e. restrict the number of reused passwords. Recommended Value: At least [ 3 ]

## Remediation

Remediation Instructions: Log into the application. Choose an organization. Hover on 'Organization' from the left side panel. Click on 'Settings' under 'CONFIGURE'. Navigate to the 'Security' section. Select the 'Used passwords' checkbox. Enter suggested value in the 'Force users to choose passwords different from their past' textbox. Click on the 'Save' button from the pop-up window at the bottom right corner.
