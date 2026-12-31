# Ensure 'External sharing' of calendars is not available
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000317
FType: Ensure 'External sharing' of calendars is not available
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-external-sharing-of-calendars-is-not-available

## Description

Ensure 'External sharing' of calendars is not available, Enhances security by preventing external sharing of calendars. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Microsoft 365 Exchange admin center, go to Organization > Sharing. Under Individual Sharing, make sure all policies are unticked.
