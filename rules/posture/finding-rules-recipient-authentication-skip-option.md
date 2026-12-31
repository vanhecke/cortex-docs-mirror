# Recipient Authentication Skip Option
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160000886
FType: Recipient Authentication Skip Option is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/recipient-authentication-skip-option

## Description

This setting determines if recipients that have recently passed authentication can skip authentication. This setting only applies to Phone Authentication, SMS Authentication, and Knowledge-Based ID checks. Recommended Value: Should be equal to [ Recipients cannot skip authentication when accessing subsequent envelopes from the same sender ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Select the suggested value for the 'Recipient Authentication Skip Option' under 'Authentication Settings'. Click on the 'Save' button.
