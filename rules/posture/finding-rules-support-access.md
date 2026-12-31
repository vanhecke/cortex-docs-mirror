# Support Access
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WEBEX_ORGANIZATION
FID: 160002137
FType: Support Access is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/support-access

## Description

This setting gives Cisco or Partner Support read-only access to the organization. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Management' section from the left panel. Click on the 'Organization Settings'. Navigate to the 'Privacy' section. Toggle the 'Allow Cisco Support read-only access to your organization' under 'Support Access' to the suggested value.
