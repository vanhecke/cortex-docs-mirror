# Azure Logic app configured with public network access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000936
FType: Azure Logic app configured with public network access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-logic-app-configured-with-public-network-access

## Description

Azure Logic Apps with public network access create a significant security risk. Publicly accessible Logic Apps are vulnerable to unauthorized access and malicious exploitation. Azure Logic Apps rely on network settings to determine their accessibility. Public network access allows any entity on the internet to interact with the Logic App, bypassing any internal security controls. This misconfiguration exposes the application to various attacks, including unauthorized data access, data exfiltration, and potentially the compromise of the entire Azure environment. The impact of this misconfiguration can range from data breaches and service disruptions to complete system compromise. Restricting public access ensures only authorized entities can interact with the Logic App, minimizing the attack surface and enhancing overall security posture. To mitigate this risk, configure Azure Logic Apps to use a private endpoint or virtual network integration. Restrict public access to specific IP addresses or networks only if absolutely necessary. Regularly review and update network configurations to maintain a strong security posture.

## Remediation

Log in to Azure portal Navigate to Logic apps Click on the reported Logic app Under 'Setting' section, click on 'Networking' On the 'Networking' page, under 'Inbound traffic configuration' section, select the 'Public network access' setting. On the 'Access Restrictions' page, review the list of access restriction rules that are defined for your app and avoid providing access to all networks. Click on 'Save'
