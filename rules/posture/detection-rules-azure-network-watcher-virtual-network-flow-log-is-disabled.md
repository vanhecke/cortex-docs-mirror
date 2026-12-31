# Azure Network Watcher virtual network flow log is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_NETWORK
Clouds: AZURE
FID: 60001531
FType: Azure Network Watcher virtual network flow log is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-watcher-virtual-network-flow-log-is-disabled

## Description

The absence of network flow logging prevents comprehensive monitoring of network traffic within virtual networks, hindering security incident detection and forensic analysis efforts. Network flow logs record information about IP traffic through Network Security Groups, providing details like source/destination IP, port, protocol, and traffic allowed/denied. If Virtual Network flow logs are disabled, there is no visibility into internal network communications. This lack of logging hinders the ability to detect anomalous traffic patterns indicative of a breach, such as data exfiltration attempts, command and control communications, or internal reconnaissance. The impact of disabled network flow logs is a significant blind spot in network security. Without these logs, it is nearly impossible to reconstruct a security incident, determine the extent of a compromise, or identify the source and destination of malicious traffic within the network. This severely impedes incident response capabilities and post-mortem analysis. Maintaining enabled flow logs is a best practice for a strong security posture, providing essential telemetry for threat hunting, compliance auditing, and network performance troubleshooting. To mitigate this misconfiguration, ensure Network Watcher flow logging is enabled for all Virtual Networks. Configure flow logs to capture all traffic that passes through Network Security Groups and direct them to a secure, immutable storage account for long-term retention. Integrate these logs with a security information and event management (SIEM) solution for real-time analysis, alerting, and correlation with other security data.

## Remediation

Manual steps: Azure Virtual Network - Manual remediation steps: Navigate to the 'Network Watcher' service in the Azure Portal. Under the 'Logs' section in the left menu, select 'Flow logs'. Click the '+ Create' button to start the configuration. On the 'Basics' tab, select your 'Subscription' and 'Flow log type' as 'Virtual network' Then select the target resource as 'Virtual network' and further checkmark the virtual network to monitor. Select the 'Storage account' where the logs will be saved. (Optional but Recommended) Click the "Analytics" tab, check 'Enable traffic analytics', and select a 'Log Analytics Workspace'. Click 'Review + create', then click 'Create' to deploy the flow log. Reference: https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-manage?tabs=portal
