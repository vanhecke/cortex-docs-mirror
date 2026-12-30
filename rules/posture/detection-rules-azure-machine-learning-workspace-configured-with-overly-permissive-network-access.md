# Azure Machine learning workspace configured with overly permissive network access

ID: posture/detection-rules-azure-machine-learning-workspace-configured-with-overly-permissive-network-access
Severity: High
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Machine Learning workspaces with overly permissive network access pose a significant security risk. Publicly accessible workspaces are vulnerable to unauthorized access and data breaches. Machine Learning workspaces, by default, can be configured to allow inbound traffic from any IP address. This misconfiguration exposes sensitive data and computational resources to malicious actors. Untrusted IPs can exploit this to gain unauthorized access, potentially leading to data exfiltration, service disruption, or complete compromise of the workspace. The impact of this misconfiguration includes data breaches, unauthorized model access, and service disruption. Restricting network access to only trusted IP addresses is crucial for maintaining the confidentiality, integrity, and availability of your Machine Learning resources. This ensures only authorized users and systems can interact with the workspace. To mitigate this risk, configure your Azure Machine Learning workspace network settings to allow inbound connections only from explicitly defined, trusted IP addresses or ranges. Regularly review and update these allowed IP addresses as needed, and leverage virtual networks and network security groups to further restrict access.

## Response

To restrict internet IP ranges on your existing Machine learning workspace, follow the below URL: https://learn.microsoft.com/en-us/azure/machine-learning/how-to-configure-private-link?view=azureml-api-2&tabs=azure-portal#enable-public-access-only-from-internet-ip-ranges-preview
