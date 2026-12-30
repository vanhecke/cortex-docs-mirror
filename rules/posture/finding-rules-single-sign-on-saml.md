# Single Sign-On / SAML

ID: posture/finding-rules-single-sign-on-saml
Severity: High
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

SAML 2.0 - based single sign-on gives your team members access to Sumo Logic by integrating with Bitium, Google Apps, Okta, OneLogin, AWS SSO, Azure AD and permission with ADFS. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Log into the application. Click on 'Administration' option from the left panel. Click on 'Security' under the 'Administration' section. Navigate to the 'SAML' tab. Click the plus (+) icon to create a new configuration. 'Add Configuration' page appears. Configure all the details required to set up SAML.
