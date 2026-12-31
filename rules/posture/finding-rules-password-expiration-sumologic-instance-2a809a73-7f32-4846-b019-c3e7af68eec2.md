# Password expiration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160000750
FType: Password expiration is misconfigured (SaaS Posture)
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-expiration-sumologic-instance-2a809a73-7f32-4846-b019-c3e7af68eec2

## Description

The number of days after which the user will be forced to change their password. Recommended Value: At most [ 90 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Password Policy' tab. Select the suggested value from the 'Password expires in' dropdown. Click on the 'Update' button.
