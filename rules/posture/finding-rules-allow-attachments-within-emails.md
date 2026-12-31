# Allow Attachments within Emails
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002195
FType: Allow Attachments within Emails is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-attachments-within-emails

## Description

Select to enable attachments on notification emails. You must also select Allow Attachments within Emails on business process security policies. Workday doesn't scan attachments for viruses. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit tenant setup - system. Go to "Allow Attachments within Emails" select the suitable option Click on "OK" button at the bottom
