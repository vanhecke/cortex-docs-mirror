# Content can be opened In external applications
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000730
FType: Content can be opened In external applications is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/content-can-be-opened-in-external-applications

## Description

This setting controls users ability to open content from Box in other applications using the same operating system. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Mobile' under the navigation tab. Navigate to the 'User Permissions for Box Mobile Application' section. Toggle the 'Content Can Be Opened In External Applications' to the suggested value. Click on the 'Save' button.
