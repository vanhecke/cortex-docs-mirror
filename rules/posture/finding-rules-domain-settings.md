# Domain Settings
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCHUB_ORGANIZATION
FID: 160002624
FType: Domain Settings is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/domain-settings

## Description

The setting allows single sign-on access for users with a domain email address. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Select your organization under 'ORGANIZATIONS' section from left panel. Click on 'Settings' from the left panel. Click on 'Security' from the left menu. Navigate to the 'Domain Settings'. Click on the 'Add Domain' button. Enter the domain details.
