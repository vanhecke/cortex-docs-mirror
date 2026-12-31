# Notify sender when mass email completes
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000181
FType: Notify sender when mass email completes is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notify-sender-when-mass-email-completes

## Description

the Notify sender when mass email completes option generates an automatic status email for each mass email sent. The subject line of the status email will include the name entered in the Mass Email Name field when the mass email was sent. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: If you want to receive mass email status message, Go to Setup > Email Administration > Deliverability. Under mass email section, Enable Notify sender when mass email completes.
