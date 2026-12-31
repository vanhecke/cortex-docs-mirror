# SOAP Content Type Checking
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001738
FType: SOAP Content Type Checking is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/soap-content-type-checking

## Description

Enables validation of a content type as text/xml and protect against invalid SOAP requests. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from 'Enforce strict security on incoming SOAP requests.' check box. Click the 'Save' button at the bottom of the section.
