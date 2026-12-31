# Personal information labeling
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000933
FType: Personal information labeling is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/personal-information-labeling

## Description

We’ll scan content in team folders and label the files that contain personal information (also called personal data or PII). After the first scan, you’ll get alerts when files with personal information in your team folders are shared outside the team. You can also create reports of all labeled files. These reports and alerts do not apply to Dash, Transfer, signature request, video project, multimedia review, screen capture, or tracked links. Recommended Value: Should be one of these values: [ Only scan team content ], [ Member and team content ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Classification' menu from left menu bar. Select suggested value for 'Personal information labeling' dropdown. Click on 'Save' button.
