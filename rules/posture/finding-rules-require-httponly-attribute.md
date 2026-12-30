# Require HttpOnly attribute

ID: posture/finding-rules-require-httponly-attribute
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Restricts session ID cookie access. A cookie with the HttpOnly attribute is not accessible via non-HTTP methods, such as calls from JavaScript. Note, if you have a custom or packaged application that uses JavaScript to access session ID cookies, selecting Require HttpOnly attribute breaks your application because it denies the application access to the cookie. The Developer Console and AJAX Toolkit debugging window are also not available if the Require HttpOnly attribute is selected. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Session Settings' section set the suggested value for the 'Require HttpOnly attribute' check box. Click 'save' at the bottom of the page.
