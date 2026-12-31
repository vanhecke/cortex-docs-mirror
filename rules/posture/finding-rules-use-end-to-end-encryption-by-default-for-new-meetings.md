# Use end-to-end encryption by default for new meetings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: RINGCENTRAL_ACCOUNT
FID: 160002781
FType: Use end-to-end encryption by default for new meetings is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/use-end-to-end-encryption-by-default-for-new-meetings

## Description

This setting gives a privacy feature that protects users' video meeting content by making it accessible only to meeting participants. When users use End-to-end encryption, the user's data is safe from all third parties, even if the RingCentral cloud is compromised. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Meetings' in the menu bar. Click on 'Meeting Settings'. Navigate to the 'Security' section. Toggle the 'Use end-to-end encryption by default for new meetings' to the suggested value.
