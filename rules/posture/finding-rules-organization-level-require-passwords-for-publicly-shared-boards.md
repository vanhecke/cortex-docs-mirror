# Organization level: Require passwords for publicly shared boards

ID: posture/finding-rules-organization-level-require-passwords-for-publicly-shared-boards
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting will apply immediately to boards previously accessible with a public link and all boards going forward will not be able to be accessed publicly without a password. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Content' section. Toggle the 'Allow public sharing' option to enable it. Check the option 'Require passwords for publicly shared boards' as per suggested value.
