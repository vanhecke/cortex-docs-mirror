# Desktop, Mobile & Web Clients
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002841
FType: Desktop, Mobile & Web Clients is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/desktop-mobile-web-clients

## Description

This policy allows restricted access to the application service to computers that are joined to Active Directory domains. Recommended Value: Should be equal to [ Company users can install and run Syncplicity only on computers joined to the following Active Directory domains: ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Desktop Clients & Add-ins' section under policies. Click on 'Active Directory' to expand. Navigate to the 'Desktop, Mobile & Web Clients'. Select the suggested value from the options listed. Enter the List of active directory domains in the textbox. Click on the 'Save' button.
