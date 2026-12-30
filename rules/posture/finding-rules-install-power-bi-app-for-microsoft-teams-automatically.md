# Install Power BI app for Microsoft Teams automatically

ID: posture/finding-rules-install-power-bi-app-for-microsoft-teams-automatically
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The Power BI app for Microsoft Teams is installed automatically for users when they use Microsoft Fabric. The app is installed for users if they have Microsoft Teams and the Power BI app is allowed in the Teams Admin Portal. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Visit Power BI using this url - https://app.powerbi.com/ Navigate to settings page from right panel. Click on Admin portal Choose the Tenant settings tab. Click on the 'Install Power BI app for Microsoft Teams automatically' under Export and sharing settings Toggle to the suggested recommended value.
