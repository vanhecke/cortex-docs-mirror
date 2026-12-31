# Enable Enhanced Position-Based Approval Chain Routing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002213
FType: Enhanced Position-Based Approval Chain Routing is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-enhanced-position-based-approval-chain-routing

## Description

Select to route Approval Chain and Consolidated Approval Chain steps by the management hierarchy of a supervisory organization using the enhanced Position-Based Approval Chain Routing functionality. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "Enable Enhanced Position-Based Approval Chain Routing" select the suitable option Click on "OK" button at the bottom
