# Azure Network Watcher Network Security Group (NSG) flow logs retention is less than 90 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000216
FType: Azure Network Watcher Network Security Group (NSG) flow logs retention is less than 90 days
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-watcher-network-security-group-nsg-flow-logs-retention-is-less-than-90-days

## Description

Azure Network Security Groups (NSGs) with flow log retention periods less than 90 days present a security risk. Insufficient log retention hinders incident response and security investigations, potentially delaying detection and remediation of security breaches. NSG flow logs, managed via the Network Watcher service, record detailed network traffic information, including allowed and denied flows. Short retention periods limit the historical data available for analysis, hindering investigation of past attacks or misconfigurations. Attackers could exploit this by remaining undetected for longer periods, potentially exfiltrating sensitive data or establishing persistent access before logs are purged. The impact of this misconfiguration is reduced visibility into network activity, increasing the mean time to detect (MTTD) and mean time to respond (MTTR) for security incidents. Maintaining at least 90 days of flow logs allows for thorough investigation of security events, identifying attack patterns and root causes, improving overall security posture. To mitigate this risk, ensure all NSGs have flow logs enabled with a retention period of at least 90 days. Regularly review and adjust the retention policy as needed, balancing storage costs with the need for adequate historical data for security analysis. Enable alerts for NSGs nearing the end of their log retention period to prevent accidental data loss.

## Remediation

Follow the below steps to update retention days for flow logs via Azure Portal: Log in to the Azure portal. Search 'Network foundation'. Under 'Virtual Network', Select 'Network security groups' Search and Click the Network security group for which you need to modify the flow log settings. Under 'Monitoring', Select 'NSG flow logs'. Click the flow log, and under 'Storage Account', Set the 'Retention days' to 90 days or greater. 'Save' your changes. Use the below command to enable flow logs for Network security group via Azure CLI: az network watcher flow-log update --name <Flow Log name> --nsg <NSG name> --resource-group <Resource Group name> --storage-account <Storage account> --enabled true --retention <Retention Days> --location <location>
