# Downloadable Mime Types
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001737
FType: Downloadable Mime Types is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/downloadable-mime-types

## Description

Prevents cross-site scripting attacks. For example, text/html forces html files to be downloaded to the client as attachments rather than viewed inline in the browser. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Provide the suggested value from 'A list of comma separated attachment mime types that do not render inline in the browser.' text field. Click the 'Save' button at the bottom of the section.
