# Turn on use of legacy TLS clients
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001375
FType: Use of legacy TLS clients is not turned on
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/turn-on-use-of-legacy-tls-clients

## Description

Exchange Online no longer supports use of TLS1.0 and TLS1.1. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to 'Exchange admin center'. Navigate to 'Settings' page from left panel. Click on 'Mail flow' setting name. On the 'Mail flow settings' panel, select suggested value for 'Turn on use of legacy TLS clients' under 'Security' section. Click on 'Save'.
