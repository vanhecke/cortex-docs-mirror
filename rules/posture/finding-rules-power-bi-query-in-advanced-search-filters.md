# Power BI query in advanced search filters
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002557
FType: Power BI query in advanced search filters is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/power-bi-query-in-advanced-search-filters

## Description

Enable or disable the creation of Power BI queries from the advanced search filters. When enabled, you have the ability to control who can create Power BI queries. If disabled, all existing Power BI advanced search reports will be revoked, and users will lose the ability to create new ones. Recommended Value: Should be equal to [ Owners ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Power BI query in advanced search filters' section. Toggle the 'Power BI query in advanced search filters' to the suggested value.
