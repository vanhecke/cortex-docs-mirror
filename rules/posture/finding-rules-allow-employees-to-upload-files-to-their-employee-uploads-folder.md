# Allow employees to upload files to their Employee Uploads folder
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BAMBOOHR_INSTANCE
FID: 160002525
FType: Allow employees to upload files to their Employee Uploads folder is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-employees-to-upload-files-to-their-employee-uploads-folder

## Description

This setting allows employees to upload files into the Employee Uploads folder. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' icon from the top right corner. Navigate to the 'Account' section. Click on 'General Settings' in the left panel. Select the suggested value for the 'Allow employees to upload files to their Employee Uploads folder' checkbox. Click on the 'Save Changes' button.
