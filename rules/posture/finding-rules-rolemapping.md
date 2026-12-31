# Rolemapping
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000234
FType: Rolemapping is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/rolemapping

## Description

When enabled, users logging in with SAML to your Datadog account will be stripped of their current roles and reassigned to new roles based on the details in their SAML assertion passed on from your Identity Provider, and the mappings listed below. Users who log in with SAML and do not have the values that map to a Datadog role will be stripped of all roles and will not be allowed to log in. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Cross-reference and validate your SAML assertion to understand your IdP’s attributes. Go to Organization Settings and click the SAML Group Mappings tab. If it is visible, ensure the Role Mappings tab is selected. Click New Mapping. A dialog box appears. Specify the SAML identity provider key-value pair that you want to associate with an existing Datadog role (either default or custom). Note: These entries are case-sensitive. For example, if you want all users whose member_of attribute has a value of Development to be assigned to a custom Datadog role called Devs: If you have not already done so, enable mappings by clicking Enable Mappings.
