# What action should the policy take on inactive sites that have not been certified by site owners or site admins after 3 notifications?

ID: posture/finding-rules-what-action-should-the-policy-take-on-inactive-sites-that-have-not-been-certified-by-site-owners
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If a SharePoint site remains inactive and is not certified by site owners or admins after three notifications, the policy enforces the action selected by the administrator. The available actions are: mark the site as read-only, mark the site as read-only for a configurable period (3, 6, 9, or 12 months) followed by archiving through Microsoft 365 Archive, or take no action (in which case notifications pause for three months and then resume if inactivity continues). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'Site lifecycle management' from left menu bar. Click on 'Edit Configuration. Select suggested value for 'What action should the policy take on inactive sites that have not been certified by site owners or site admins after 3 notifications?' checkbox. Click on 'Save' button.
