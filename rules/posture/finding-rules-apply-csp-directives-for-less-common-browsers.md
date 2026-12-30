# Apply CSP directives for less common browsers

ID: posture/finding-rules-apply-csp-directives-for-less-common-browsers
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

To help protect your users against clickjacking attacks, Salesforce applies the Content-Security-Policy: frame-ancestors HTTP header directive to the pages that Salesforce serves when that directive is supported. To extend clickjack protection to more users, include that directive in the rare cases when Salesforce can’t identify whether the requesting app or specialized browser supports the directive. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From Setup, in the Quick Find box, enter Session Settings, and then select Session Settings. In the Content Security Policy (CSP) Directive Rendering section, select Apply CSP directives for less common browsers, and then save your changes.
