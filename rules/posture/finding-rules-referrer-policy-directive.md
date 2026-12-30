# Referrer Policy Directive

ID: posture/finding-rules-referrer-policy-directive
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The HTTP referrer policy directive for pages served by Salesforce. The default is origin-when-cross-origin. If referrerPolicy is false, this value has no effect. Recommended Value: Should be one of these values: [ origin-when-cross-origin ], [ no-referrer ], [ no-referrer-when-downgrade ], [ origin ], [ same-origin ], [ strict-origin ], [ strict-origin-when-cross-origin ], [ unsafe-url ]

## Response

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'HTTP Referrer Policy'. Click 'save' at the bottom of the page.
