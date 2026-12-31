# Okta Account Management Policy
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000056
FType: Okta Account Management Policy is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/okta-account-management-policy

## Description

Enables assurance enforcement for account management operations using an authentication policy. The Okta account management policy is a type of authentication policy. It defines the requirements when users enroll in authenticators, recover their passwords, and unlock their accounts. Its rule-based framework lets you enforce phishing resistance throughout the user journey, from onboarding to authentication and recovery. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for and will be listed based on your subscription level. Select whether you want to auto-enroll your org in all future Early Access features. You'll receive an email when your org is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; they don't immediately prompt you to view or accept those limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Okta Account Management Policy to enable.
