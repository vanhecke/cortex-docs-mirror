# IP Address/Range
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: VMWARE_ORGANIZATION
FID: 160002881
FType: IP Address/Range is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ip-address-range

## Description

This setting enforces access to the whitelisted IPs. This will add an extra layer of security to the organization. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on 'profile name' at the top right corner. Click on 'change organization'. Select the 'organization' from the dropdown. Click on 'Organization' from the left side menu. Click on 'Authentication Policy' under the 'Organization' menu. Click on the 'IP address/range' under the nav tab. Toggle 'IP address/range is deactivated' as per the suggested value. Click on 'Active' under the pop-up.
