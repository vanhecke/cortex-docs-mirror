# Manage General channel posting permissions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001970
FType: Manage General channel posting permissions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/manage-general-channel-posting-permissions

## Description

You can change who can post messages in the #general channel. This channel will be read-only for anyone without permission to post. Recommended Value: Should be equal to [ Admins Only ]

## Remediation

Remediation Instructions: From your desktop, open the #general channel. Click the channel name in the conversation header. Select the Settings tab. Next to Posting permissions, click Edit. Select who can post and reply to messages. If you're specifying specific people, you can select up to 100. Click Save Changes.
