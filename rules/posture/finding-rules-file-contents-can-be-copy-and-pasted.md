# File contents can be copy and pasted
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000732
FType: File contents can be copy and pasted is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/file-contents-can-be-copy-and-pasted

## Description

This setting allows you to control users ability to copy text to their device clipboard and paste it elsewhere. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Mobile' under the navigation tab. Navigate to the 'User Permissions for Box Mobile Application' section. Toggle the 'File Contents Can Be Copy and Pasted' to the suggested value. Click on the 'Save' button.
