# Hide Access code in the routing order
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160000889
FType: Hide Access code in the routing order is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hide-access-code-in-the-routing-order

## Description

This setting allows the user to enable and set requirements for the format of access codes used for an additional measure of recipient security and to enable the automatic Access Code Generator. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Select the suggested value for the 'Hide Access Code in the routing order' under 'General Authentication Settings'. Click on the 'Save' button.
