# Upload custom apps

ID: posture/finding-rules-upload-custom-apps
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting determines if a user can upload a custom app package in the Teams app. Turning it on lets you create or develop a custom app to be used personally or across your organization without having to submit it to the Teams app store. Uploading a custom app also lets you test an app before you distribute it more widely by only assigning it to a single user or group of users. Read more about how to Manage custom and sideloaded apps in Teams admin center. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Team apps' from left panel. Click on 'Setup policies'. Click on 'Global (Org-wide default)' policy name. Toggle the 'Upload custom apps' to suggested value. Click on 'Save' button.
