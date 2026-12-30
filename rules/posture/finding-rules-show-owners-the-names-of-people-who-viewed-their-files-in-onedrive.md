# Show owners the names of people who viewed their files in OneDrive

ID: posture/finding-rules-show-owners-the-names-of-people-who-viewed-their-files-in-onedrive
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting lets you control whether the owner of a shared file can see on the file card the people who only view (and don't edit) the file in OneDrive. The file card appears when users hover over a file name or thumbnail in OneDrive. The info includes the number of views on the file, the number of people who viewed it, and the list of people who viewed it. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'sharing' under policies. Select suggested value for 'Choose expiration and permissions options for Anyone links.' checkbox. Click on 'Save' button.
