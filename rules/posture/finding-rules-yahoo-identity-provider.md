# Yahoo Identity Provider

ID: posture/finding-rules-yahoo-identity-provider
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Adding Yahoo as an external identity provider (IdP) gives users the option to sign in with their Yahoo accounts when accessing the application. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log into the application. Click on 'PingIdentity' from the left navigation panel. Select Environments. Click on the 'Connections' icon from the left side panel. Navigate to the 'Identity Providers' section. Select the suggested value for the toggle button next to 'Yahoo'. Click on the 'Disable' button from the confirmation pop-up.
