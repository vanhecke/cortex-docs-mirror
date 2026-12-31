# Honor DMARC record policy when the message is detected as spoof
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001395
FType: Honor DMARC record policy when the message is detected as spoof is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/honor-dmarc-record-policy-when-the-message-is-detected-as-spoof

## Description

This setting turns on honoring the sender's DMARC policy for explicit email authentication failures. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Anti-phishing' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Action' section and click on 'Edit actions'. On the 'Edit actions' panel, under the 'Message actions' select suggested value for 'Honor DMARC record policy when the message is detected as spoof'. Click on 'Save'.
