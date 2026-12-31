# Edit vulnerable Certificate Authority setting (ESC6)
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000295
FType: Edit vulnerable Certificate Authority setting (ESC6) is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/edit-vulnerable-certificate-authority-setting-esc6

## Description

Edit vulnerable Certificate Authority setting (ESC6) to address security weaknesses and prevent potential compromise of your certificate infrastructure. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To disable “user specifying SAN” setting, execute the following command and then restart the certsvc service: certutil -setreg policy EditFlags -EDITF_ATTRIBUTESUBJECTALTNAME2 net stop certsvc & net start certsvc
