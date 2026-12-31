# Anti-Virus Scanning
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SAP_ARIBA_TENANT
FID: 160001700
FType: Anti-Virus Scanning is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/anti-virus-scanning

## Description

SAP Ariba can scan files uploaded using both the user interface and the SAP Ariba integration toolkit. Recommended Value: Should be equal to [ Yes ]

## Remediation

Remediation Instructions: Log into application using username and password. Click on Manage and then click on Core Administration option. Click Intelligent Configuration Manager Manage Configurations. Click on Continue to go to the Intelligent Configuration Manager workspace. Click on Buying and Invoicing tab. Click on Privacy Management tab. Select 'SAP-controlled Parameters' from type dropdown. Check the parameter status for 'Perform virus scan when upload file'.
