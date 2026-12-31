# Enable AJAXEvaluate
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001755
FType: AJAXEvaluate is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-ajaxevaluate

## Description

Restricts arbitrary client script execution using the system API on the server side. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Enable the AJAXEvaluate processor' check box. Click the 'Save' button at the bottom of the section.
