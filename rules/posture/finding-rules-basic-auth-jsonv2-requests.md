# Basic Auth : JSONv2 Requests
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001734
FType: JSONv2 Requests is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/basic-auth-jsonv2-requests

## Description

Designates if incoming JSONv2 requests should require basic authorization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Require basic authentication for incoming JSONv2 requests' check box. Click the 'Save' button at the bottom of the section.
