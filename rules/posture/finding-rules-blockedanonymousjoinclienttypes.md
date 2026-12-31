# BlockedAnonymousJoinClientTypes
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001557
FType: BlockedAnonymousJoinClientTypes is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/blockedanonymousjoinclienttypes

## Description

This setting allows users to join a Teams meeting anonymously using a Teams client or using a custom application built using Azure Communication Services. When anonymous meeting join is enabled, both types of clients might be used by default. This optional parameter can be used to block one of the client types that can be used. If both clients are specified, this is equivalent to disabling anonymous join completely. Recommended Value: Should be equal to [ ACS,Teams ]

## Remediation

Remediation Instructions: Use 'Connect-MicrosoftTeams' powershell cmdlet to connect to MicrosoftTeams module. Use the following command to update the configuration to recommended value. Run 'Set-CsTeamsMeetingPolicy -Identity Global -BlockedAnonymousJoinClientTypes ACS,Teams'.
