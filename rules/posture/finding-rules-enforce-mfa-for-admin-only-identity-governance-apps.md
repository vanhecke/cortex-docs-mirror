# Enforce MFA for admin-only Identity Governance apps
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000061
FType: MFA for admin-only Identity Governance apps is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-mfa-for-admin-only-identity-governance-apps

## Description

This feature makes MFA mandatory for access to admin-only Identity Governance apps. In Identity Engine, the Admin App Policy applies to these Identity Governance apps. In Classic Engine, any authentication policy rules that protect these Identity Governance apps are updated from single-factor to 2-factor. If you disable this feature, the changes will not be automatically reverted; therefore, you must manually edit the rules to allow single-factor access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization (org) in all future Early Access (EA) features. You'll receive an email when your organization is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and do not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Enforce MFA" for admin-only Identity Governance apps to enable.
