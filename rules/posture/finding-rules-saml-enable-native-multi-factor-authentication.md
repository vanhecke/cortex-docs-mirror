# SAML - Enable Native Multi-Factor Authentication
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002238
FType: SAML - Enable Native Multi-Factor Authentication is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/saml-enable-native-multi-factor-authentication

## Description

To enable: SAML for your tenant, select the Enable SAML Authentication check box. Workday-delivered multifactor authentication for SAML on authentication policies, select the Enable Native Multi-Factor Authentication check box. You can use SAML authentication and delegated authentication concurrently. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon from the top right. Click on 'Workbench'. Click on 'Account Administration'. Navigate to the 'Actions' section and click on 'Edit Tenant Setup-Security'. Select a suggested value for the 'Enable SAML Authentication' checkbox. Select an option from for 'Enable Native Multi-Factor Authentication '. Click on the 'OK' button at the bottom.
