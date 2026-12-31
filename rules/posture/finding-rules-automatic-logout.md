# Automatic Logout
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: QUALTRICS_ORGANIZATION
FID: 160001683
FType: Automatic Logout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatic-logout

## Description

Organization members will be automatically logged out after a specified time of inactivity/idle time. Recommended Value: At most [ 120 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Main menu' icon from the top left corner. Click on the 'Admin' option. Click on the 'Security' tab. Enter the suggested value in the textbox against 'Minutes of inactivity until automatic logout'. Click on the 'Save Security Settings' button.
