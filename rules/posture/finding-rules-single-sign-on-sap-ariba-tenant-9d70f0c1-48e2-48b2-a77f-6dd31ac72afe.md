# Single Sign-On
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SAP_ARIBA_TENANT
FID: 160003061
FType: SSO is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/single-sign-on-sap-ariba-tenant-9d70f0c1-48e2-48b2-a77f-6dd31ac72afe

## Description

This setting allows enforcement of Single Sign-On so that all organization members must authenticate via an identity provider (IdP). Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into application using username and password. Click on Manage and then click on Core Administration option. Click Intelligent Configuration Manager Manage Configurations. Click on Continue to go to the Intelligent Configuration Manager workspace. Click on Buying and Invoicing tab. Click on Privacy Management tab. Select 'SAP-controlled Parameters' from type dropdown. Check the parameter status for 'Application.PasswordAdapters.PasswordAdapter1.CorpAuthURL'.
