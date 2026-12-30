# Uncommon increase in Azure Microsoft Graph API request sizes

ID: analytics/uncommon-increase-in-azure-microsoft-graph-api-request-sizes
Severity: Informational
Type: analytics
MITRE: Exfiltration Over Alternative Protocol (T1048)
Tactics: Exfiltration (TA0010)
Data sources: Azure Audit Log, Microsoft Graph Logs
Modules: Cloud
Tags: Microsoft Graph Activity Logs

An identity executed multiple Microsoft Graph actions, leading to an uncommon increase in API request sizes.

## Goal

Exfiltrate data over Microsoft Graph API.

## Response

Check the identity's role designation in the organization. Check if there are additional calls executed by the identity.

## Variation 1: Unusual Azure high-volume data transfer

Name: Unusual Azure high-volume data transfer
Severity: Medium

## Variation 2: Suspicious Azure data transfer by identity

Name: Suspicious Azure data transfer by identity
Severity: Medium

## Variation 3: Unusual data transfer from multiple Azure tenants

Name: Unusual data transfer from multiple Azure tenants
Severity: Low
