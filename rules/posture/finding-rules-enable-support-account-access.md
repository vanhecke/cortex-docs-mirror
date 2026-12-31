# Enable Support Account Access
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002098
FType: Support Account Access is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-support-account-access

## Description

Grant permission for approved Sumo Logic support agents to access your account. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Administration' option from the left panel. Navigate to on 'Account Security Settings'. Click on 'Policies' tab. Navigate to Sumo Logic Auditing (1st option). Set the suggested value for 'Enable Support Account Access' checkbox.
