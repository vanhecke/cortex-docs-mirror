# Recipient Authentication Settings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160000884
FType: Recipient Authentication Settings is not properly configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/recipient-authentication-settings

## Description

This setting determines whether recipient authentication is required, configurable by the sender, or disabled for the account. This setting applies to Phone Authentication, SMS Authentication, and Knowledge-Based ID checks. Recommended Value: Should be equal to [ Any recipient must authenticate on every envelope sent from this account ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Select the suggested value for 'Recipient Authentication Settings' under 'Authentication Settings'. Click on the 'Save' button.
