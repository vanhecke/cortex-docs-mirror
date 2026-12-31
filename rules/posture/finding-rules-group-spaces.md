# Group Spaces
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002136
FType: Group Spaces is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/group-spaces

## Description

This setting will limit access to only join group spaces owned by the organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'External Communication' section. Select the option except 'Allow all external messaging' for 'External messaging'. Toggle the 'Limit access to only join group spaces owned by your organization' to the suggested value.
