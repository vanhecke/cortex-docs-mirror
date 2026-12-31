# Apply Routing Restrictions during Delegation
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002212
FType: Apply Routing Restrictions during Delegation is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/apply-routing-restrictions-during-delegation

## Description

Select to apply business process routing restrictions to delegates. When routing restrictions prevent Workday from routing a business process to a delegate, Workday routes the business process to an alternate delegate. You can select an alternate delegate when you manage delegation settings. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "EApply Routing Restrictions during Delegation" select the suitable option Click on "OK" button at the bottom
