# Enterprise Federation
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: VMWARE_ORGANIZATION
FID: 160002885
FType: Enterprise Federation is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enterprise-federation

## Description

Enterprise federation enables Single Sign-on for users in your organization. It also allows to sync active directory to manage access of users and groups. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'profile name' at the top right corner. Click on 'change organization'. Select the 'organization' from the dropdown. Click on 'Organization' from the left side menu. Click on 'Enterprise Federation' under the 'Organization' menu. Click on 'Setup'. Enter the required details. Click on the 'Submit' button.
