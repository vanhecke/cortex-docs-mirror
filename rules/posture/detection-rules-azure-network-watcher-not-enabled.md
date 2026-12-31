# Azure Network Watcher not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_NETWORK_WATCHER_INSTANCE
Clouds: AZURE
FID: 60000973
FType: Azure Network Watcher not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-watcher-not-enabled

## Description

Lack of network visibility due to disabled Network Watcher in a region presents a significant misconfiguration, impeding effective monitoring and diagnosis of network resources, and hindering the ability to promptly detect and respond to potential network security incidents and performance issues. Network Watcher provides crucial capabilities for monitoring, diagnosing, and logging network traffic within virtual networks. Without it, an organization loses essential insights into network flow data, security group configurations, and connectivity status. This absence creates blind spots, making it challenging to identify anomalous network activity, potential data exfiltration, or the presence of malicious actors. Attackers could exploit this lack of visibility to establish command and control channels or move laterally undetected, prolonging their presence within the environment. The immediate impact of this misconfiguration includes delayed detection and response to security incidents, potentially leading to prolonged compromise, data breaches, and service disruptions. Without diagnostic tools, root cause analysis for network-related issues becomes arduous, increasing mean time to resolution (MTTR) and operational overhead. Enabling Network Watcher is a best practice that ensures continuous network surveillance, supports forensic investigations, and maintains a robust security posture against evolving threats. To mitigate this misconfiguration, enable Network Watcher for all active regions within your subscription. Ensure that network security group flow logs are configured and routed to a centralized log analytics workspace or storage account for comprehensive analysis and retention. Regularly review and analyze the collected network data to identify suspicious patterns, policy violations, and potential security threats, thereby strengthening overall network security.

## Remediation

Note: Enabling Network Watcher will incur costs. There are additional costs per transaction to run and store network data. For high- volume networks these charges will add up quickly. To enable Network Watcher, follow the below URL: https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-create?tabs=portal#enable-network-watcher-for-your-region
