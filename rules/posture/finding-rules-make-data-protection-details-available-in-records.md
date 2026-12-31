# Make data protection details available in records
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000143
FType: Make data protection details available in records is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/make-data-protection-details-available-in-records

## Description

The Individual object stores details about data protection and privacy preferences. That way, you can respect your customers' wishes for how you handle their personal data. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Data Protection and Privacy' in the quick find box and go to it. Click edit. Set the suggested value for the 'Make data protection details available in records' check box. Click 'save'.
