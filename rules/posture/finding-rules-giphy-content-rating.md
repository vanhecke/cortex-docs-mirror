# Giphy content rating
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001495
FType: Giphy content rating is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/giphy-content-rating

## Description

This setting controls the amount of adult content allowed with Giphys in chat. Recommended Value: Should be equal to [ Strict ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Click on the 'Admin' option from the 'Candy box' icon on the left. Navigate to 'Admin centers' and click on 'Teams'. Expand 'Messagings' from left panel. Click on 'Messaging policies'. Click on 'Global (Org-wide default)' policy name. Select suggested option from 'Giphy content rating' dropdown menu. Click on 'Save' button.
