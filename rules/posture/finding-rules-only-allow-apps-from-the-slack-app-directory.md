# Only allow apps from the Slack App Directory

ID: posture/finding-rules-only-allow-apps-from-the-slack-app-directory
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Authorized apps can only be allowed from the Slack App Directory to organization members. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Settings' from the left panel and click on the 'Organization policies' option. Click on the 'Apps' tab. Navigate to the 'Slack Marketplace Installations' section and click on the 'Add Policy button'. Select the suggested value for 'Require apps from Slack Marketplace' checkbox. Click on the 'Save Policy' button.
