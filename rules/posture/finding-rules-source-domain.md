# Source Domain
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: VMWARE_ORGANIZATION
FID: 160002882
FType: Source Domain is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/source-domain

## Description

This setting determines which domains are allowed to access the organization. This will add an extra layer of security to the organization. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'profile name' at the top right corner. Click on 'change organization'. Select the 'organization' from the dropdown. Click on 'Organization' from the left side menu. Click on 'Authentication Policy' under the 'Organization' menu. Click on the 'Source Domain' under the nav tab. Toggle 'Source domain(s) are locked' as per suggested value. Enter a valid domain name. Click on the 'Save' button.
