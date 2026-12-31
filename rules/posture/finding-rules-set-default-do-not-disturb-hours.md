# Set default Do Not Disturb hours
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001968
FType: Default Do Not Disturb hours is not set
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/set-default-do-not-disturb-hours

## Description

Org Owners and Org Admins can add an org policy to set default DND hours for all workspaces in an org. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click your organization name in the sidebar. Hover over Tools & settings, then click Organization settings. Click Settings in the left column. Then, click Organization Policies. Next to When to pause notifications, click Add Policy. Check the box next to Disable notifications during specific hours and select the default hours when members will not receive notifications. Click Save Policy.
