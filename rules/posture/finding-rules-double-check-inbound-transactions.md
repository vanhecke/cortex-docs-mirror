# Double Check Inbound Transactions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001789
FType: Double Check Inbound Transactions is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/double-check-inbound-transactions

## Description

Enables double-checking of security on inbound transactions during form submission, adding an extra layer of table validation before a form renders in the browser. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to 'System Security' from the home page, then click 'High Security Properties' Select the suggested value from the 'Double check security on inbound transactions during form submission (rights are always checked on form generation)' check box. Click the 'Save' button at the bottom of the section.
