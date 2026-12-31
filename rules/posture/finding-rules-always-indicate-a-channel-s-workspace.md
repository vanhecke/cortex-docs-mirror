# Always indicate a channel’s workspace
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001961
FType: Always indicate a channel’s workspace is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/always-indicate-a-channel-s-workspace

## Description

For selected workspaces, workspace names or icons will always appear next to channel names in the Home sidebar and channel headers. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From your desktop, click your organization name in the sidebar. Hover over Tools & settings, then click Organization settings. Click Settings on the left, then select Organization settings. Click Edit next to Always indicate a channel’s workspace. Click Save button to finish.
