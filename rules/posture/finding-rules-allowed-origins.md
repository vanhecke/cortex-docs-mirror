# Allowed Origins
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: YOUTRACK_INSTANCE
FID: 160002937
FType: Allowed Origins is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allowed-origins

## Description

This setting allows to enter a line-separated list of origins for which cross-origin requests are allowed. Recommended Value: At least [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Server Settings'. Click on 'Global Settings'. Navigate to the 'Server Configuration' tab. Specify the suggested value for 'Allowed Origins' under the Resource Sharing. Click on the 'Save' button.
