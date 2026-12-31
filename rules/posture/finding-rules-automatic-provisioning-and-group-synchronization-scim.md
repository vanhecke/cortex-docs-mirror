# Automatic Provisioning and Group Synchronization (SCIM)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: TABLEAU_SITE
FID: 160002108
FType: Automatic Provisioning and Group Synchronization (SCIM) is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatic-provisioning-and-group-synchronization-scim

## Description

This setting allows a third-party identity provider to manage users on the site. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' gear icon from the left panel. Click on the 'Authentication' tab. Navigate to the 'Automatic Provisioning and Group Synchronization (SCIM)' section. Select the suggested value for 'Enable SCIM' checkbox.
