# Activate security jump start (ACL rules) plugin for ServiceNow
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000426
FType: Security jump start (ACL rules) plugin for ServiceNow is not activated
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/activate-security-jump-start-acl-rules-plugin-for-servicenow

## Description

Enable the security jump start plugin in ServiceNow to quickly set up and enforce ACL rules. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: If this plugin is not activated on your instance, contact ServiceNow Support. Activating the plugin at this point might modify security access to tables already in use in a production environment. If an administrator is interested in the new ACL rules the plugin provides, you can manually create one or more of them in an existing instance if needed. This list of ACLs may be used as a guideline in that case.
