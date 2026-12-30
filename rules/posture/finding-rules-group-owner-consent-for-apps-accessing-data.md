# Group owner consent for apps accessing data

ID: posture/finding-rules-group-owner-consent-for-apps-accessing-data
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting will configure whether group owners are allowed to consent for applications to access user's organization's data for the groups they own. Recommended Value: Should be equal to [ Do not allow group owner consent ]

## Response

Remediation Instructions: Log into the application. Click on 'Microsoft Entra ID' under 'Azure Services'. Click on 'Enterprise applications' from left menu. Click on 'Consent and permissions' under 'security' section from left menu. Select the suggested value for 'Group owner consent for apps accessing data'. Click on save button.
