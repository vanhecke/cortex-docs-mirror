# IDP MyAccount Password API
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000055
FType: IDP MyAccount Password API is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idp-myaccount-password-api

## Description

The MyAccount Password API provides operations to enroll, update, and delete passwords. Recommended Value: Should be equal to [ ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for and based on your subscription are listed. Select whether you want to auto-enroll your organisation in all future Early Access features. You will receive an email when your organisation is auto-enrolled in an EA feature or if the auto-enrolment fails. Auto-enrollment also includes Early Access features with known limitations, and they do not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to the IDP's MyAccount password API to enable.
