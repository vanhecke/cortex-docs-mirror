# Azure App Services FTP deployment is All allowed
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000498
FType: Azure App Services FTP deployment is All allowed
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-services-ftp-deployment-is-all-allowed

## Description

Azure App Services with FTP deployment set to 'All allowed' are vulnerable to unauthorized access. Attackers could intercept FTP credentials transmitted in clear text over unencrypted networks, gaining control of application code. Azure App Services offer FTP deployment as a feature, enabling code updates via FTP. However, using 'All allowed' for FTP deployment creates a significant security risk. Unencrypted FTP traffic is easily intercepted, exposing credentials and allowing attackers to modify or steal application code, potentially leading to data breaches or service disruptions. The impact of this misconfiguration is significant; unauthorized code changes could introduce malware, compromise sensitive data, or disrupt service availability. Restricting FTP access is crucial for maintaining application integrity and preventing unauthorized modifications. A robust security posture requires limiting access only to trusted sources. Mitigate this risk by restricting FTP deployment access to specific IP addresses or virtual networks. Consider migrating to FTPS for secure FTP connections, encrypting sensitive data in transit. If FTP is unnecessary, completely disable FTP deployment to eliminate this attack vector.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Following recommendation steps are for resources hosted in App Service, Premium and Windows Consumption plans, Log in to the Azure Portal Select 'App Services' from the left pane Select the reported App Services Go to 'Configurations' under 'Settings' Click on 'General settings' Select 'FTPS only' or 'Disabled' for 'FTP state' under 'Platform settings' Click on 'Save' If Function App Hosted in Linux using Consumption (Serverless) Plan follow below steps Azure CLI Command FTP Disable - "az functionapp config set --ftps-state Disabled --name MyFunctionApp --resource-group MyResourceGroup" FTPS only - "az functionapp config set --ftps-state FtpsOnly --name MyFunctionApp --resource-group MyResourceGroup"
