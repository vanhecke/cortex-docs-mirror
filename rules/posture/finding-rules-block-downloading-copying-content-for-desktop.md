# Block Downloading & copying content for Desktop

ID: posture/finding-rules-block-downloading-copying-content-for-desktop
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Members are prevented from downloading files or copying data out of the Slack desktop app. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on 'Security settings. Navigate to the 'Device setting' section. Click on the 'Edit' button next to 'Downloading & copying content'. Select the suggested value for the 'Block file downloads on desktop' checkbox. Enter the IP address in the 'Allowed IP ranges for downloads' textbox. Click the 'Save' button.
