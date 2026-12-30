# Enable group invites

ID: posture/finding-rules-enable-group-invites
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting determines whether users can invite groups to collaborate in folders. Enabling group invites allows collaborators with editor, co-owner, or owner permissions to invite group collaborators and modify their permissions on those items. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on the 'Admin Console' at the bottom left corner. Click on 'Enterprise Settings' in the left menu. Click on 'Content & Sharing' under the navigation tab. Navigate to the 'Collaborating on Content' section. Select the suggested value for 'Allow users to invite group collaborators to items' checkbox. Click on the 'Save' button.
