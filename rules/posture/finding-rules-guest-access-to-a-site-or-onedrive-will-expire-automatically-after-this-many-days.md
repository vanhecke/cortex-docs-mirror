# Guest access to a site or OneDrive will expire automatically after this many days

ID: posture/finding-rules-guest-access-to-a-site-or-onedrive-will-expire-automatically-after-this-many-days
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If your administrator has set an expiration time for guest access, each guest that you invite to the site or with whom you share individual files and folders will be given access for a certain number of days. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the Microsoft Sharepoint Admin portal https://-admin.sharepoint.com/. Click on 'sharing' under policies. Select suggested value for 'Guest access to a site or OneDrive will expire automatically after this many days' checkbox. Click on 'Save' button.
