# Open In Restriction Policy
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002846
FType: Open In Restriction Policy is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/open-in-restriction-policy

## Description

This setting allows for the most flexibility as an end user but introduces the ability for data leakage to occur on mobile devices. For extra security and safety, disallow this feature. Recommended Value: Should be equal to [ Disallow mobile users the option to open files in third party applications ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Mobile Apps' section under policies. Click on 'Security' to expand. Navigate to the 'Open In Restriction Policy'. Select the suggested value from the options listed. Click on the 'Save' button.
