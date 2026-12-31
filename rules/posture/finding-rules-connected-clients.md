# Connected Clients
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: TABLEAU_SITE
FID: 160002109
FType: Connected Clients is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/connected-clients

## Description

This setting allows clients automatically connect to the Tableau Cloud site. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' gear icon from the left panel. Click on the 'Authentication' tab. Navigate to the 'Connected Clients' section. Select the suggested value for 'Let clients automatically connect to this Tableau Cloud site' checkbox.
