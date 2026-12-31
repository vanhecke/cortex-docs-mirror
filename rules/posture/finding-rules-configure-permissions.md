# Configure Permissions
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000734
FType: Permissions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/configure-permissions

## Description

This setting allow users to request folders they own, co-own or can edit. Its a recommend setting to users. Recommended Value: Should be equal to [ Owners/co-owners and editors (recommended) ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Content & Sharing' under the navigation tab. Navigate to the 'File request' section. Click on the 'Configure Permissions'. Select the suggested value for 'Configure Permissions' from 'Configure Permissions' pop up. Click on the 'Save' button.
