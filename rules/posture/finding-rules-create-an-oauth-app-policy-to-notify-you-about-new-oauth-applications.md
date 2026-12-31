# Create an OAuth app policy to notify you about new OAuth applications
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000342
FType: Create an OAuth app policy to notify you about new OAuth applications is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/create-an-oauth-app-policy-to-notify-you-about-new-oauth-applications

## Description

Set up an OAuth app policy to receive notifications about new OAuth applications, ensuring they are reviewed and approved. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Defender for Cloud Apps portal, go to the OAuth app policy page. Select the policy severity and application (if relevant). Select filters according to your business requirements. (Optional) Configure alerts settings such as email and text message notifications. (Optional) Configure governance actions to revoke the app.
