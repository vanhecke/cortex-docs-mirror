# Manage permissions for the Slack analytics dashboard
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001973
FType: Manage permissions for the Slack analytics dashboard is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/manage-permissions-for-the-slack-analytics-dashboard

## Description

Choose who can view the analytics dashboard, Workspace Owners and Workspace Admins can limit access to owners and admins for the workspaces they manage. Recommended Value: Should be equal to [ Workspace Owners and Admins only ]

## Remediation

Remediation Instructions: From your desktop, click your workspace name in the top left. Select Tools & settings from the menu, then click Workspace settings. (If you manage more than one workspace, choose one from the drop-down menu.) Select the Permissions tab. Find Workspace Analytics, then click Expand. Open the drop-down menu to select who will be allowed to access analytics. Click Save.
