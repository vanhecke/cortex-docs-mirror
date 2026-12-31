# Azure Log Analytics workspace configured with overly permissive network access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_LOG_ANALYTICS_WORKSPACE
Clouds: AZURE
FID: 60000898
FType: Azure Log Analytics workspace configured with overly permissive network access
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-log-analytics-workspace-configured-with-overly-permissive-network-access

## Description

Azure Log Analytics workspaces with overly permissive network access are vulnerable to unauthorized data access and manipulation. Untrusted IPs can query or ingest data, potentially exposing sensitive information. Log Analytics workspaces allow configuring network access via virtual networks. Open network access enables anyone to query the workspace, bypassing intended security controls. This misconfiguration exposes sensitive logs and potentially allows attackers to exfiltrate data or disrupt monitoring. Such a misconfiguration exposes sensitive operational data and logs to unauthorized access, leading to data breaches, operational disruptions, and compliance violations. Restricting network access ensures only authorized resources, defined through Private Link Scopes, can interact with the workspace. To mitigate this risk, configure your Log Analytics workspaces to restrict network access. Use Azure Monitor Private Link Scopes to explicitly define trusted sources. Regularly review and update these configurations to maintain a secure posture and prevent unauthorized access.

## Remediation

Manual steps: Azure Log Analytics Workspace - Manual remediation steps: Log in to Azure Portal Go to Log Analytics workspaces dashboard Click on the reported Log Analytics workspace Under the 'Settings' menu, click on 'Network Isolation' Create a Azure Monitor Private Link Scope if it is not already created by refering: https://docs.microsoft.com/en-us/azure/azure-monitor/logs/private-link-configure#create-an-azure-monitor-private-link-scope After creating, Under 'Virtual networks access configuration', Set 'Accept data ingestion from public networks not connected through a Private Link Scope' to 'No' and Set 'Accept queries from public networks not connected through a Private Link Scope' to 'No' Click on 'Save'
