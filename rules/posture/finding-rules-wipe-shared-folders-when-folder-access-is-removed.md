# Wipe Shared Folders when Folder Access is Removed

ID: posture/finding-rules-wipe-shared-folders-when-folder-access-is-removed
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting is used when a user no longer has access to a shared folder; that folder will be automatically wiped from all connected devices. Recommended Value: Should be equal to [ When a user is removed from a shared Syncplicity folder, permanently delete the folder on all the user’s computers and devices ]

## Response

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on the 'Remote Wipe' to expand. Navigate to the 'Wipe Shared Folders when Folder Access is Removed'. Select the suggested value from the options listed. Click on the 'Save' button.
