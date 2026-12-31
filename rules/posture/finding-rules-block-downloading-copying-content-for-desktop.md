# Block Downloading & copying content for Desktop
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001932
FType: Downloading & copying content for Desktop is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/block-downloading-copying-content-for-desktop

## Description

Members are prevented from downloading files or copying data out of the Slack desktop app. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on 'Security settings. Navigate to the 'Device setting' section. Click on the 'Edit' button next to 'Downloading & copying content'. Select the suggested value for the 'Block file downloads on desktop' checkbox. Enter the IP address in the 'Allowed IP ranges for downloads' textbox. Click the 'Save' button.
