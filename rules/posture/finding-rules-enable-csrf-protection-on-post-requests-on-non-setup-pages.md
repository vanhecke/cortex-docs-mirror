# Enable CSRF protection on POST requests on non-setup pages

ID: posture/finding-rules-enable-csrf-protection-on-post-requests-on-non-setup-pages
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Protects against Cross Site Request Forgery (CSRF) attacks by modifying non-Setup pages. Non-Setup pages include a random string of characters in the URL parameters or as a hidden form field. With every GET and POST request, the application checks the validity of this string of characters. The application doesn't execute the command unless the value found matches the expected value. This setting is selected by default for all orgs. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Cross-Site Request Forgery (CSRF) Protection' section set the suggested value for the 'Enable CSRF protection on POST requests on non-setup pages' check box. Click 'save' at the bottom of the page.
