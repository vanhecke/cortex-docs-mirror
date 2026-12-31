# Enable an additional authentication method
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: TABLEAU_SITE
FID: 160002106
FType: Additional authentication method is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-an-additional-authentication-method

## Description

This setting supports multiple authentication types, which can configure on the Authentication page. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' gear icon from the left panel. Click on the 'Authentication' tab. Navigate to the 'Authentication types' section. Select the suggested value for 'Enable an additional authentication method' checkbox.
