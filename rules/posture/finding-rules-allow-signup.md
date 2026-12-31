# Allow Signup
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CROWDIN_ORGANIZATION
FID: 160002609
FType: Allow Signup is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-signup

## Description

This setting enables the user to join the organization without receiving an invitation via email or a shareable link and will allow project managers to manage permissions. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the user icon in the top menu bar and select 'Organization Settings'. Click on 'Authentication' from the left side bar. Navigate to 'Security Options' section. Toggle the 'Allow Signup' button as per suggested value.
