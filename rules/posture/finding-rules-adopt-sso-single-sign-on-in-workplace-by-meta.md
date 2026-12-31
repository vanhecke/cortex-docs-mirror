# Adopt SSO (Single sign on) in Workplace by Meta
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/adopt-sso-single-sign-on-in-workplace-by-meta

## Description

Implement Single Sign-On (SSO) in Workplace by Meta to streamline user access with a single set of credentials, enhancing security and user experience. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In order to enable SSO authentication in Workplace you will need to: Have access to your Identity Provider's configuration settings. Have a System Administrator role assigned in Workplace. Have a corresponding account in the Identity Provider with the same email as the Workplace user you are logged in with (i.e. which uses the same email address to authenticate both in Workplace and in the Identity Provider). This is essential to test SSO and complete Workplace configuration correctly. In the Admin Panel, select Security. Click on the Authentication tab. Check the Single Sign-On (SSO) checkbox. Click +Add New SSO Provider. Type in the values provided by your Identity Provider into the relevant fields: SAML URL, SAML Issuer URL, SAML Logout Redirect (Optional), SAML Certificate. Scroll to the bottom of the section and click the Test SSO button. This will result in a popup window appearing with your Identity Provider login page presented. Enter your credentials to authenticate. Once the test has been completed successfully, scroll to the bottom of the page and click Save button. If required, Configure SSO as the default authentication for new users by selecting SSO in the Default to new users drop-down. To comply with the control, the adoption rate must be above 80%.
