# Check UI Action Conditions Before Execution
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001730
FType: Check UI Action Conditions Before Execution is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/check-ui-action-conditions-before-execution

## Description

Checks conditions on UI actions before execution, adding an extra layer of validation on table UI actions before a form renders in the browser. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Check conditions on UI actions before execution, normally the conditions are only checked during form rendering' check box. Click the 'Save' button at the bottom of the section.
