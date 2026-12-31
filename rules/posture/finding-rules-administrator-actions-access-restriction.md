# Administrator Actions Access Restriction
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002855
FType: Administrator Actions Access Restriction is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/administrator-actions-access-restriction

## Description

Syncplicity administrators can perform admin actions from any IP address. This setting allows you to ensure company administrators are using an approved IP address when performing actions from portal or API calls. Users can limit access to a range of approved IP addresses. When the administrator tries to perform actions from IP addresses outside of these ranges, User can display a custom error message. Recommended Value: Should be equal to [ Administrators can only perform admin actions from the following IP address ranges: ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Settings'. Click on 'Privileges based upon IP address' under the 'Administrator' section. Select the suggested value from the options. Enter the 'IP addresses'. Click on the 'Submit' button.
