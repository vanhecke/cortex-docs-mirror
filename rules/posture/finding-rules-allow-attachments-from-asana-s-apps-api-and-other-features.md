# Allow attachments from Asana's apps, API, and other features
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ASANA_WORKSPACE
FID: 160000664
FType: Allow attachments from Asana's apps, API, and other features is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-attachments-from-asana-s-apps-api-and-other-features

## Description

Super admins can turn off file attachments to meet specific security and compliance requirements, and control the apps you can attach files from. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to 'Asana' application. Click on dropdown near 'profile' icon. Click on 'Admin console'. From Left menu navigate to 'Security. Click on 'File attachment options'. Check for 'Allow attachments from Asana's apps' setting.
