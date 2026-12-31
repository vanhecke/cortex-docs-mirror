# Azure Data Factory (V2) configured with overly permissive network access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_DATA_FACTORY_V2
Clouds: AZURE
FID: 60000613
FType: Azure Data Factory (V2) configured with overly permissive network access
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-data-factory-v2-configured-with-overly-permissive-network-access

## Description

Azure Data Factory (V2) instances with overly permissive network access represent a significant security risk. Publicly accessible Data Factories can be targeted for data exfiltration or unauthorized access, compromising sensitive data and violating compliance requirements. Azure Data Factory (V2) relies on network configurations to control access. By default, Data Factories can be accessible from any network, posing a considerable threat. Attackers could exploit this misconfiguration to gain unauthorized access to sensitive data processed by the Data Factory, potentially leading to data breaches and operational disruptions. The impact of this misconfiguration is severe, ranging from data breaches and financial losses to reputational damage and regulatory penalties. Restricting network access to authorized entities only enhances security posture by limiting the attack surface and mitigating the risk of unauthorized access or data exfiltration. To mitigate this risk, configure Azure Data Factory (V2) instances with a managed virtual network and private endpoints. This ensures that only authorized entities within the virtual network can access the Data Factory. Regularly review and update network access rules, removing any unnecessary or overly permissive configurations. Restrict access to trusted IPs only.

## Remediation

Manual steps: Azure Data Factory V2 - Manual remediation steps: Login to Azure portal Navigate to 'Data factories' Click on the reported Data factory Select 'Networking' under 'Settings' from left panel In 'Private endpoint connections' tab, Create a private endpoint as per your requirement. Once Private endpoint is created; In 'Network access' tab, Select the 'Private endpoint' Click on 'Save'
