# Prevent users to request a certificate valid for arbitrary users based on the certificate template (ESC1)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000287
FType: Users to request a certificate valid for arbitrary users based on the certificate template (ESC1) is not prevented
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/prevent-users-to-request-a-certificate-valid-for-arbitrary-users-based-on-the-certificate

## Description

Prevent users from requesting certificates that are valid for arbitrary users based on the certificate template (ESC1). This helps prevent privilege escalation and unauthorized access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Identify the vulnerable certificate template. Perform at least one of the following possible remediations: Disable the “Supply in the request” configuration. Remove EKU’s enabling user authentication (e.g Client Authentication). Remove overly permissive enrollment permissions, which allows any user to enroll certificate based on that certificate template. Enable “CA certificate manager approval” requirement.
