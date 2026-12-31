# Client Generated Scripts Sandbox
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001765
FType: Client Generated Scripts Sandbox is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/client-generated-scripts-sandbox

## Description

Enables script sandboxing. Only those business rules and script includes marked as client callable are available, while certain back-end API calls are not. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Run client generated scripts (AJAXEvaluate and query conditions) inside of a reduced rights 'sandbox'. Click the 'Save' button at the bottom of the section.
