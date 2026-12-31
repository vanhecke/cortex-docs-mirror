# Azure Application Insights configured with overly permissive network access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APPLICATION_INSIGHTS_COMPONENT
Clouds: AZURE
FID: 60000896
FType: Azure Application Insights configured with overly permissive network access
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-application-insights-configured-with-overly-permissive-network-access

## Description

Azure Application Insights instances with overly permissive network access represent a significant security risk. Public network access allows unauthorized data ingestion and query execution, potentially exposing sensitive application data. Application Insights network access settings control which networks can interact with it. Allowing unrestricted public access bypasses network segmentation and exposes the service to malicious actors. Untrusted IPs can exploit this misconfiguration to exfiltrate data or disrupt application monitoring. The impact of this misconfiguration includes data breaches, unauthorized access to application telemetry, and service disruptions. Restricting access to authorized networks only protects against unauthorized access and ensures data confidentiality and integrity. This best practice aligns with the principle of least privilege. To mitigate this, configure Application Insights to only accept connections from specific, trusted virtual networks via Private Link. Ensure that only authorized Azure Monitor Private Link Scopes have access. Regularly review and update network access settings to maintain a strong security posture.

## Remediation

Manual steps: Azure Application Insights Component - Manual remediation steps: Log in to Azure Portal Go to Application Insights dashboard Click on the reported Application Insights Under the 'Configure' menu, click on 'Network Isolation' Create a Azure Monitor Private Link Scope if it is not already created by referring: https://docs.microsoft.com/en-us/azure/azure-monitor/logs/private-link-configure#create-an-azure-monitor-private-link-scope After creating, Under 'Virtual networks access configuration', Set 'Accept data ingestion from public networks not connected through a Private Link Scope' to 'No' and Set 'Accept queries from public networks not connected through a Private Link Scope' to 'No' Click on 'Save'
