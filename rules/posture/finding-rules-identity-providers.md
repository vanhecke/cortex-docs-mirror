# Identity Providers

ID: posture/finding-rules-identity-providers
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Using an external identity provider allows linked users to authenticate using the credentials provided by the external identity provider. An external identity provider includes mapping PingOne user attributes to attributes from the identity provider. Recommended Value: At least [ 1 ]

## Response

Remediation Instructions: Log into the application. Click on 'PingIdentity' from the left navigate panel. Select Environments. Click on the 'Connections' icon from the left side panel. Navigate to the 'Identity Providers' section. Click on the 'External IDPs' from the left panel. Click on the 'Add Provider' button. Select the identity providers from the listed options. Add the required details and save the changes.
