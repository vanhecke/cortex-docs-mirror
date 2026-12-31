# Only internal users can access public filters
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002555
FType: Only internal users can access public filters is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/only-internal-users-can-access-public-filters

## Description

Allow logged users only to access public filters. If disabled, anyone on the internet with a link can view data in the public filter. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Only internal users can access public filters' section. Toggle the 'Only internal users can access public filters' to the suggested value.
