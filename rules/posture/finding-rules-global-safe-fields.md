# Global Safe Fields
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SENTRY_ORGANIZATION
FID: 160003051
FType: Global Safe Fields is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/global-safe-fields

## Description

This setting allows ignoring field names from data scrubbers. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Navigate to settings in the left panel. Select 'Security & Privacy' under the organization. Navigate to DATA SCRUBBING. Enter suggested value for 'Global Safe Fields'.
