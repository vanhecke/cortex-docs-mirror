# Outgoing Folder Sharing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002836
FType: Outgoing Folder Sharing is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/outgoing-folder-sharing

## Description

This policy setting allows to restriction of outgoing folder shares to a defined list of email domains to which outgoing sharing should be permitted to allow collaboration with trusted companies. Recommended Value: Should be equal to [ Specific Domains ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on 'Folder Sharing' to expand. Navigate to the 'Outgoing Folder Sharing'. Select the suggested value from the tab. Enter the valid domain in the text box. Select the 'Sync drive only' option for 'sharing restriction'. Click on the 'Save' button.
