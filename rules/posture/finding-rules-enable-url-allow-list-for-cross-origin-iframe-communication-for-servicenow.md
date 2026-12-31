# Enable URL allow list for cross-origin iframe communication for ServiceNow
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000413
FType: URL allow list for cross-origin iframe communication for ServiceNow is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-url-allow-list-for-cross-origin-iframe-communication-for-servicenow

## Description

Configure a URL allow list for cross-origin iframe communication in ServiceNow to control and secure iframe interactions. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Set the following property 'glide.ui.concourse.onmessage_enforce_same_origin' as true. For setting ServiceNow properties, see Add system property documentation.
