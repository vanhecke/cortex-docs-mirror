# Allow shared links
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000722
FType: Allow shared links is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-shared-links

## Description

This setting defines the content type that is allowed to be shared for content owned by managed users. Recommended Value: Should be equal to [ Nothing, restrict sharing ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Content & Sharing' under the navigation tab. Navigate to the 'Shared links' section. Select the suggested value for 'Allow Shared Links for'. Click on the 'Save' button.
