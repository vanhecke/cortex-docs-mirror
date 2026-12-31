# Escape Jelly
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001788
FType: Escape Jelly is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/escape-jelly

## Description

Forces escape of all scripts injected into Jelly. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Forces all scripts injected in Jelly to be escaped by default.' check box. Click the 'Save' button at the bottom of the section.
