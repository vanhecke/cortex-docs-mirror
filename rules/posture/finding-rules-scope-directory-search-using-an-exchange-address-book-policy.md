# Scope directory search using an Exchange address book policy
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001524
FType: Scope directory search using an Exchange address book policy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/scope-directory-search-using-an-exchange-address-book-policy

## Description

When On, hides the Search teams box and public teams listing in Join or create a team in Teams. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Teams" tab in the left panel by clicking on it. Click and navigate to "Teams settings". Scroll down to "Search by name" section and expand by clicking on it. Toggle the "Scope directory search using an Exchange address book policy" to recommended value. Click on "Save".
