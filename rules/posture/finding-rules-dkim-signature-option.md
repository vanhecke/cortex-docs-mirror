# DKIM Signature Option
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: QUALTRICS_ORGANIZATION
FID: 160001697
FType: DKIM Signature Option is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/dkim-signature-option

## Description

DKIM (Domain Keys Identified Mail) is an email authentication technique that allows the receiver to check that an email was indeed sent and authorized by the owner of that domain. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Main menu' icon from the top left corner. Click on the 'Admin' option. Click on the 'Organization Setting' tab. Click on the 'Email' option from the left panel. Select a suggested value for the checkbox of the 'Add an email body-length tag in DKIM-Signature headers'. Click on the 'Apply' button.
