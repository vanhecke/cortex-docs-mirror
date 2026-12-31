# Allow Javascript tags in Embedded HTML
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001733
FType: Allow Javascript tags in Embedded HTML is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-javascript-tags-in-embedded-html

## Description

Disables support for embedding HTML JavaScript code created using the [code] tag. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Allow embedded HTML (using [code] tags) to contain Javascript tags' check box. Click the 'Save' button at the bottom of the section.
