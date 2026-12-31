# Create a custom activity policy to get alerts about suspicious usage patterns
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000340
FType: Create a custom activity policy to get alerts about suspicious usage patterns is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/create-a-custom-activity-policy-to-get-alerts-about-suspicious-usage-patterns

## Description

Develop a custom activity policy to receive alerts on suspicious usage patterns, helping to detect potential security threats. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Defender for Cloud Apps portal, go to the Create activity policy page. Select the policy severity. Configure filters according to your business requirements. (Optional) Configure alert settings such as email and text message notifications. (Optional) Configure governance actions as required.
