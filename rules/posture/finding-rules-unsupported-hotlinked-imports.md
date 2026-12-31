# Unsupported Hotlinked Imports
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002066
FType: Unsupported Hotlinked Imports is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/unsupported-hotlinked-imports

## Description

This setting can restrict access to unsupported hotlinked imports, which are dependencies in XML custom JavaScript Extensions that directly refer to Splunk product code. Recommended Value: Should be equal to [ Unsupported Hotlinked Imports restricted ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the 'Server Settings' under the 'System' section. Click on 'Internal Library Settings'. Select the restriction option for the 'Unsupported Hotlinked Imports' button to restrict unsupported hotlinked imports as per the suggested value.
