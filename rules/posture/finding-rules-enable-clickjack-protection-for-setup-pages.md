# Enable clickjack protection for Setup pages

ID: posture/finding-rules-enable-clickjack-protection-for-setup-pages
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Protects against clickjack attacks on setup Salesforce pages. Clickjacking is also known as a user interface redress attack. (Setup pages are available from the Setup menu). Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Clickjack Protection' section set the suggested value for the 'Enable clickjack protection for Setup pages' check box. Click 'save' at the bottom of the page.
