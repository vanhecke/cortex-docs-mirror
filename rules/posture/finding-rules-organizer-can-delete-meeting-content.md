# Organizer can delete meeting content
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: GOTOMEETING_ORGANIZATION
FID: 160002654
FType: Organizer can delete meeting content is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organizer-can-delete-meeting-content

## Description

This setting disallows the Organizer to delete the content of the meeting. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Navigate to the 'Admin Center'. Click on the 'Go to Admin Center'. Click on 'Admin Setting' from the left panel. Navigate to the 'CONTENT SHARING SETTINGS' section. Click on the 'EDIT' button. Select the suggested value for 'Delete meeting content' checkbox. Click on the 'Save' button.
