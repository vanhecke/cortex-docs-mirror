# Allow All Origins
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: YOUTRACK_INSTANCE
FID: 160002936
FType: Allow All Origins is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-all-origins

## Description

This setting allows access from all origins with the REST API. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' icon in the top right corner. Click on 'Server Settings'. Click on 'Global Settings'. Navigate to the 'server configuration' tab. Select the suggested value for the 'Allow All Origins' checkbox under Resource Sharing. Click on the 'Save' button.
