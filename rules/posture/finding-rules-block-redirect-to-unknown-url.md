# Block Redirect to Unknown URL

ID: posture/finding-rules-block-redirect-to-unknown-url
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

When true, blocks redirects to unknown URLs that are provided in the state parameter of the OAuth response during a server-side callback. Redirects are allowed when the URL is in the same host or domain as the site, or is allow-listed in the Embedded Login salesforce-allowed-domains meta tag. When false, all redirects are allowed. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: From the Setup page search 'Digital Experiences' in the quick find box and select Settings. Set the suggested value for the 'Block Redirect to Unknown URL' check box. Click 'save' at the bottom or the top of the section.
