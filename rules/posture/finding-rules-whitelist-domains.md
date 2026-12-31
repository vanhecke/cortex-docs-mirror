# Whitelist Domains
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: FEATUREOS_ORGANIZATION
FID: 160002630
FType: Whitelist Domains is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/whitelist-domains

## Description

This setting will allow the user to add customers to the Organization and add members to Private Board from the set email domain upon successful login. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Dashboard' gear icon on the top right corner. Click on the 'Organization Settings' under 'ORGANIZATION' section from the left panel. Navigate to the 'Advanced' tab. Click on the 'Configure' button next to the 'Whitelist Domains'. Enable the toggle button of 'Private Board Access'. Enable the toggle button of 'Add as Customers'. Select from the listed allowed domains as per the suggested value in the 'Whitelisted Domains' dropdown.
