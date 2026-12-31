# Enforce Scoped ACL Access for Information Request Playbooks
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SERVICENOW_INSTANCE
FID: 160001907
FType: Scoped ACL Access for Information Request Playbooks is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enforce-scoped-acl-access-for-information-request-playbooks

## Description

If glide.enforce_security_scope.sn_gsm_info_req is not set to "true" then unexpected access could be granted to playbook data for the Information Request playbooks feature. If set to the insecure value, ACLs from all scopes are considered when granting access to playbook data in the scope master table. This would expose information request playbooks data. Set the property to the secure value of "true" to only consider ACLs from the sn_gsm_info_req scope when granting access. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Use the Navigation Filter (All > Filter) to filter on 'sys_properties.list'. Use the search field to locate the property named 'glide.enforce_security_scope.sn_gsm_info_req'. If the property is defined, it will appear in the search results. Click the property in the search results to edit its value. Otherwise, click 'New' to define the property. Enter the suggested value shown above. If the property was already defined, click 'Update'. If you are defining the property, click 'Submit'.
