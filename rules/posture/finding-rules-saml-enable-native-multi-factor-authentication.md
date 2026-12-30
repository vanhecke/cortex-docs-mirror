# SAML - Enable Native Multi-Factor Authentication

ID: posture/finding-rules-saml-enable-native-multi-factor-authentication
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

To enable: SAML for your tenant, select the Enable SAML Authentication check box. Workday-delivered multifactor authentication for SAML on authentication policies, select the Enable Native Multi-Factor Authentication check box. You can use SAML authentication and delegated authentication concurrently. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable SAML Authentication' checkbox. Select an option from for 'Enable Native Multi-Factor Authentication '. Click on the 'OK' button at the bottom.
