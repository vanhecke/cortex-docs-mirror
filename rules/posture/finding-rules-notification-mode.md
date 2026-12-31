# Notification mode
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001529
FType: Notification mode is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/notification-mode

## Description

This setting controls the type of notification sent to a security desk or team when someone calls emergency services. You can set it to just send a notification to them, or if they can, join an emergency call muted or unmuted. Recommended Value: Should be equal to [ NotificationOnly ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Voice" tab in the left panel by clicking on it. Click and navigate to "Emergency policies" and then click on "Calling policies" tab in right panel. Click on "Global (Org-wide default)" policy. Add a new or edit existing emergency numbers and use the dropdown "Notification mode" to recommended value. Click on "Apply".
