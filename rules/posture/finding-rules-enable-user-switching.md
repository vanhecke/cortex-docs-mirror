# Enable user switching

ID: posture/finding-rules-enable-user-switching
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

If Enable user switching is true, users can log in to other orgs by selecting their profile picture and using the Switcher. You must also enable the Enable caching and autocomplete on login page setting. If false, the Switcher isn’t enabled and your org doesn’t appear in Switchers on other orgs. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'Enable user switching' check box. Click 'save' at the bottom of the page.
