# Regulate apps with priority account consent
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000315
FType: Regulate apps with priority account consent is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/regulate-apps-with-priority-account-consent

## Description

Regulate apps with priority account consent, Improves security by regulating apps that have priority account consent. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In app governance, open the predefined "Unusual activity from an app with priority account consent" policy and activate it. While you have the policy open, you can add an action to take on unused apps and add exceptions.
