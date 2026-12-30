# Store recordings outside your country/region

ID: posture/finding-rules-store-recordings-outside-your-country-region
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If you want to store meeting recordings outside of your country/region, turn on both this setting and Meeting recording. This setting isn't applicable to recordings stored in OneDrive or SharePoint. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Meetings' from left panel. Click on 'Meeting Policies'. Click on 'Global (Org-wide default)' policy name. Navigate to 'Recording & transcription' section. Toggle the 'Store recordings outside of your country or region' to suggested value. Click on 'Save' button.
