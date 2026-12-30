# Teams and Skype for Business users in external organizations

ID: posture/finding-rules-teams-and-skype-for-business-users-in-external-organizations
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Determines which external domains your Teams users can communicate with (chat, call, meet). By default all domains allowed. You can instead allow only specific domains or block specific domains. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Users' from left panel. Click on 'External access'. Navigate to the 'Teams and Skype for Business users in external organizations' section. Select suggested value from the options listed in 'Choose which external domains your users have access to' dropdown list. Click on the 'Save' button.
