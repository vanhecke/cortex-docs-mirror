# Allowed IPs
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002949
FType: Allowed IPs is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allowed-ips-zoho-one-organization-1f80125b-e889-4279-9031-ff0423ca5180

## Description

Restrict users to access accounts only from the specific IP address. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' & the side dashboard will open. Click on the 'Allowed IPs' tab. Click on the 'Add IP address' button. Select the suggested value for 'Restrict your users to access their accounts only from the specific IP address'. Click on the 'Add' button.
