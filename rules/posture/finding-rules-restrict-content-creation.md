# Restrict content creation

ID: posture/finding-rules-restrict-content-creation
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting determines who can create and delete folders, files, and bookmarks at the root level of your Box instance. Select this option to prevent all non-admin managed users from creating, deleting, and moving folders in their 'All Files' section. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Content & Sharing' under the navigation tab. Navigate to the 'Content creation' section. Select the suggested value for 'Only admins can create and delete first-level folders, files, and bookmarks' checkbox. Click on the 'Save' button.
