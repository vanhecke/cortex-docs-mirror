# Basic Auth : SOAP Requests
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001757
FType: SOAP Requests is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/basic-auth-soap-requests

## Description

Designates if incoming SOAP requests should require basic authorization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Require basic authorization for incoming SOAP requests' check box. Click the 'Save' button at the bottom of the section.
