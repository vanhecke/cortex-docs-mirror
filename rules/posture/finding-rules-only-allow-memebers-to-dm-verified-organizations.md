# Only allow Memebers to DM verified Organizations
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001967
FType: Only allow Memebers to DM verified Organizations is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/only-allow-memebers-to-dm-verified-organizations

## Description

When disabled, members can only accept invitations from verified organizations. Invitations can always be sent to any organization. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From your desktop, click your workspace name in the sidebar. Select Tools & settings from the menu, then click Organization settings. Click Slack Connect in the left sidebar, then select Settings. Click on Direct messages, go to 'Let members accept DM invitations from unverified organizations'. Uncheck the toggle next to Enable. Click Save Setting.
