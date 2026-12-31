# IP exempt zone
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000054
FType: IP exempt zone is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ip-exempt-zone

## Description

Use this feature to allow traffic from specific gateway IPs, irrespective of Okta ThreatInsight configurations, blocked network zones, or IP change events within Identity Threat Protection with Okta AI. Your global session policy and authentication policies remain applicable and may prevent access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature, or if auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and do not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to IP Exempt Zone to enable.
