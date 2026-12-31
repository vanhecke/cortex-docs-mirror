# Recipient Authentication Triggers
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCUSIGN_ORGANIZATION
FID: 160000885
FType: Recipient authentication is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/recipient-authentication-triggers

## Description

This setting adjusts the number of times recipients have to authenticate. This setting applies to Phone Authentication, SMS Authentication, Knowledge-Based ID, and Access Code checks. Recommended Value: Should be equal to [ Every time a recipient accesses an envelope ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Settings' from the top menu. Click on 'Security Settings' from the left side panel. Select the suggested value for 'Recipient Authentication Triggers' under 'Authentication Settings'. Click on the 'Save' button.
