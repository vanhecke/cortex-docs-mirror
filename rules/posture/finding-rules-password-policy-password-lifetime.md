# Password policy: Password lifetime
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002576
FType: Password lifetime is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-policy-password-lifetime

## Description

Defines how long a password remains valid before the user must change it (e.g., every 30 days), limiting exposure from stale credentials. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Password policy: Password lifetime' section. Toggle the 'Password policy: Password lifetime' to the suggested value.
