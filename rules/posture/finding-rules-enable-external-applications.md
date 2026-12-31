# Enable External Applications
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SHAREFILE_ACCOUNT
FID: 160002807
FType: External Applications is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-external-applications

## Description

Determines whether users can open downloaded files outside of the Citrix Files application. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of 'Setting' from the left panel. Click on 'Admin Settings'. Click on the 'Security' option from the extended left panel. Click on 'Configure Device Security'. Navigate to 'Custom'. Select suggested for 'Enable External Applications'. Click on the 'Save' button.
