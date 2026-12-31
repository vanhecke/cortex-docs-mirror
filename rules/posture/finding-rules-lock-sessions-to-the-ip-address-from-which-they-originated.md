# Lock sessions to the IP address from which they originated
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000147
FType: Lock sessions to the IP address from which they originated is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lock-sessions-to-the-ip-address-from-which-they-originated

## Description

Indicates whether user sessions are locked to the IP address from which the user logged in (true) or not (false). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Session Settings' section set the suggested value for the 'Lock sessions to the IP address from which they originated' check box. Click 'save' at the bottom of the table.
