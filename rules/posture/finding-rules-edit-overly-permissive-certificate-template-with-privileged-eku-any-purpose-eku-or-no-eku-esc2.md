# Edit overly permissive Certificate Template with privileged EKU (Any purpose EKU or No EKU) (ESC2)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000291
FType: Edit overly permissive Certificate Template with privileged EKU (Any purpose EKU or No EKU) (ESC2)
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/edit-overly-permissive-certificate-template-with-privileged-eku-any-purpose-eku-or-no-eku-esc2

## Description

Edit overly permissive Certificate Templates with privileged EKU (Any purpose EKU or No EKU) (ESC2) to prevent the misuse of certificates for unintended purposes, such as code signing or authentication. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Identify the vulnerable certificate template. Perform at least one of the following possible remediations: Remove EKU’s enabling arbitrary usage (e.g. Any purpose). Remove overly permissive enrollment permissions, which allows any user to enroll certificate based on that certificate template. Enable “CA certificate manager approval” requirement.
