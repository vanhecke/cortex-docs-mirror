# Enable the common attachments filter
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001397
FType: Common attachments filter is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-the-common-attachments-filter

## Description

This setting enables or disables common attachment blocking - also known as the Common Attachment Types Filter. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Anti-malware' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Protection settings' section and click on 'Edit protection settings'. On the 'Edit protection settings' panel, select suggested value for 'Enable the common attachments filter'. Click on 'Save'.
