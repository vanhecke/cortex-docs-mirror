# Configure users
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BOX_ORGANIZATION
FID: 160000733
FType: Users is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/configure-users

## Description

This setting allows users to request files and metadata from anyone via a link. Recipients are directed to a webpage with instructions to upload files without being collaborated into the Box folder. Recommended Value: Should be equal to [ Enable for select users and groups ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Content & Sharing' under the navigation tab. Navigate to the 'File request' section. Click on 'Configure Users'. Select the suggested value 'Configure users' from the 'Configure File Request' pop up. Enter the users & groups name in textbox. Click on the 'Save' button.
