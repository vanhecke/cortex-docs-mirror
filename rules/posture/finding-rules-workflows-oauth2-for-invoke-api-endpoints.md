# Workflows OAuth2 for Invoke API Endpoints
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000070
FType: Workflows OAuth2 for Invoke API Endpoints is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/workflows-oauth2-for-invoke-api-endpoints

## Description

Invoke Workflows API endpoints using the secure OAuth 0 authorization protocol provided through your Okta organization's authorization server. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature or if auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; they don't immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Workflows OAuth2" for Invoke API Endpoints to enable.
