# Azure Network Watcher Network Security Group (NSG) flow logs are disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000212
FType: Azure Network Watcher Network Security Group (NSG) flow logs are disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-watcher-network-security-group-nsg-flow-logs-are-disabled

## Description

Azure Network Security Groups (NSGs) lacking flow logs present a significant security risk, hindering effective network traffic monitoring and incident response. Network Watcher's NSG flow logs provide crucial insights into network traffic patterns, including allowed and denied flows, source/destination IPs and ports, and associated network interfaces. Disabling these logs limits visibility into potential attacks, data breaches, or misconfigurations, making threat detection and response significantly more challenging. Untrusted IP addresses accessing resources can go unnoticed, potentially leading to unauthorized access and data exfiltration. The impact of this misconfiguration is reduced threat detection capabilities, delayed incident response, and increased vulnerability to attacks. Comprehensive network visibility is critical for security posture management, enabling quicker identification and mitigation of security incidents. Enabled NSG flow logs provide this crucial visibility, allowing security teams to proactively identify and address threats. To mitigate this risk, ensure all NSGs have flow logs enabled. Regularly review and analyze these logs for suspicious activity. Configure appropriate alerting mechanisms to notify security teams of unusual traffic patterns. Implement a process for promptly investigating and addressing any security alerts generated from NSG flow log analysis.

## Remediation

Manual steps: Azure Security Group - Manual remediation steps: Follow the below steps to enable flow logs for Network security group via Azure Portal: Log in to the Azure portal. Search 'Network foundation'. Under 'Virtual Network', Select 'Network security groups' Search and Click the Network security group for which you need to modify the flow log settings. Under 'Monitoring', Select 'NSG flow logs'. Select the flow log with Status 'Disabled', Click on 'Enable' at the top. Confirm the flow log name and click 'Enable' at the bottom. Use the below command to enable flow logs for Network security group via Azure CLI: az network watcher flow-log update --name <Flow Log name> --nsg <NSG name> --resource-group <Resource Group name> --storage-account <Storage account> --enabled true --location <location>
