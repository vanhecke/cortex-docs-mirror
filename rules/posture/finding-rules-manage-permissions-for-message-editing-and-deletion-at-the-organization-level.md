# Manage permissions for message editing and deletion at the Organization level
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001969
FType: Manage permissions for message editing and deletion at the Organization level is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/manage-permissions-for-message-editing-and-deletion-at-the-organization-level

## Description

Org Owners and Org Admins can set an org policy to determine message editing permissions for every workspace in their org. They can choose to allow members to edit a message any time, never, or within a specific time period after sending it. Recommended Value: Should be equal to [ Anytime ]

## Remediation

Remediation Instructions: From your desktop, click your workspace name in the sidebar. Select Tools & settings from the menu, then click Organization settings. Click Settings in the left sidebar, then select Organization Policies. Click the Permissions tab. Next to Message Editing & Deletion, click Add Policy. Under Allow editing, select how long members will have to edit their messages. Click Save Policy, then Create Policy to confirm.
