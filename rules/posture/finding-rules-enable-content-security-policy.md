# Enable Content Security Policy

ID: posture/finding-rules-enable-content-security-policy
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The Lightning Component framework already uses Content Security Policy (CSP), the W3C standard to control the source of content that can be loaded on a page. The “Enable Stricter Content Security Policy” setting additionally prohibits the use of unsafe-inline for script-src to mitigate the risk of cross-site scripting attacks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Content Security Policy protection' section set the suggested value for the 'Enable Stricter Content Security Policy' check box. Click 'save' at the bottom of the page.
