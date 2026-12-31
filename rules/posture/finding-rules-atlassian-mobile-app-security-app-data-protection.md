# Atlassian mobile app security - App data protection
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000347
FType: Atlassian mobile app security - App data protection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/atlassian-mobile-app-security-app-data-protection

## Description

Implement data protection measures within Atlassian mobile apps to safeguard sensitive information. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To set this policy: Go to Security and Mobile app policy in the Atlassian admin dashboard. Click on "Create mobile app policy" or "edit" (in case a policy already exists). Mark all the three options: Disable sharing, saving or backing up content from the mobile app. Disable screenshots and screen recording of the mobile app. Disable cutting or copying content from the mobile app. Note that all the three options must be checked in order to comply.
