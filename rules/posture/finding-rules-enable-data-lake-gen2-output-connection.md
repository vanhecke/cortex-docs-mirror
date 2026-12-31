# Enable Data Lake Gen2 output connection
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000185
FType: Data Lake Gen2 output connection is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-data-lake-gen2-output-connection

## Description

Create a remote connection using the Azure Data Lake output connector to write .csv data from Salesforce Data Pipelines to Microsoft Azure Data Lake Storage Gen2 when using Data Prep. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From Setup, in the Quick Find box, enter Analytics, select Analytics, and then Settings. Set 'Enable Azure Data Lake output connection' to the suggested value. Click Save.
