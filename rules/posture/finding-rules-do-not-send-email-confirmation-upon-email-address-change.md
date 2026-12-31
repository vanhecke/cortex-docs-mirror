# Do not send email confirmation upon email address change
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002563
FType: Do not send email confirmation upon email address change is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/do-not-send-email-confirmation-upon-email-address-change

## Description

if enabled, the email address will be changed immediately, without confirmation by the user. The user would only receive an email informing them that the change of their email address has been performed. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Do not send email confirmation upon email address change' section. Toggle the 'Do not send email confirmation upon email address change' to the suggested value.
