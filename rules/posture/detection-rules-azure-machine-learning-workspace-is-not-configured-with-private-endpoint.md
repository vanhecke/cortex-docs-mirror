# Azure Machine learning workspace is not configured with private endpoint

ID: posture/detection-rules-azure-machine-learning-workspace-is-not-configured-with-private-endpoint
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Machine Learning workspaces lacking private endpoints expose sensitive data to untrusted IPs, increasing the risk of unauthorized access and data breaches. Azure Machine Learning workspaces communicate over public networks by default. Without private endpoints, data is accessible from any IP address, including malicious actors. This exposes the workspace to attacks such as data exfiltration, unauthorized model training, and service disruptions. Untrusted IPs can easily exploit this misconfiguration. A compromised workspace could lead to significant data loss, regulatory fines, and reputational damage. Employing private endpoints ensures that only authorized virtual networks can access the workspace, significantly reducing the attack surface and mitigating these risks. This best practice enhances security and compliance. Implement private endpoints for all Azure Machine Learning workspaces. Restrict access to only trusted virtual networks via network security groups. Regularly review and update allowed IP addresses and network configurations to maintain a strong security posture.

## Response

Login to Azure portal Navigate to 'Azure Machine Learning' dashboard Click on the reported Azure Machine learning workspace Configure Private endpoint connections under 'Networking' from left panel. For information refer: https://learn.microsoft.com/en-us/azure/machine-learning/how-to-configure-private-link
