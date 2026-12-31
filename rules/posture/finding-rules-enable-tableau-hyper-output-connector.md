# Enable Tableau Hyper Output Connector
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000188
FType: Tableau Hyper Output Connector is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-tableau-hyper-output-connector

## Description

Push your prepared data from Salesforce Data Pipelines into Tableau Online with the Tableau Online Output connector and Data Prep recipes. Your transformed, merged, and cleaned data is pushed to Tableau Online as a .hyper file for further analysis. For example, prepare historical Opportunity data for struggling products in Salesforce Data Pipelines, and then use Tableau Online’s analytics tools to identify helpful trends to optimize deals. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Analytics, select Analytics, and then Settings. Set 'Enable Tableau Online output connection' to the suggested value. Click Save.
