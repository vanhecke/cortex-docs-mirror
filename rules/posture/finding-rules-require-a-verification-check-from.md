# Require a verification check from
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001578
FType: Verification check from is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-a-verification-check-from

## Description

Check that everyone joining from outside the company is a real person. This will prevent unwanted guests. Recommended Value: Should be equal to [ AnonymousUsersAndUntrustedOrganizations ]

## Remediation

Remediation Instructions: Login to teams admin portal (https://admin.teams.microsoft.com/). Expand the "Meetings" tab in the left panel by clicking on it. Click and navigate to "Meeting policies". Click on "Global (Org-wide default)" policy. Scroll to "Meeting join & lobby" section and click to expand. Use the dropdown "Require a verification check from" to select the recommended value. Click on "Save".
