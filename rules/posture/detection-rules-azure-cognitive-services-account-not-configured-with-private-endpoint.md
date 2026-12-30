# Azure Cognitive Services account not configured with private endpoint

ID: posture/detection-rules-azure-cognitive-services-account-not-configured-with-private-endpoint
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Cognitive Services accounts lacking private endpoints expose sensitive data to untrusted IPs, increasing the risk of unauthorized access and data breaches. This misconfiguration allows connections from any network, bypassing network security controls and potentially exposing sensitive data processed by the Cognitive Services account. Azure Cognitive Services offers the ability to configure private endpoints, enabling secure access via Azure Private Link. Without a private endpoint, all traffic is accessible publicly, exposing the service to malicious actors. Attackers could exploit this to gain unauthorized access, potentially exfiltrating sensitive data or disrupting service availability. The impact of this misconfiguration is significant, potentially leading to data breaches, regulatory non-compliance, and reputational damage. Enforcing private endpoints restricts access to authorized virtual networks only, improving the security posture and mitigating risks from untrusted networks and malicious actors. This best practice ensures data confidentiality and integrity. To mitigate this risk, configure a private endpoint for each Azure Cognitive Services account. This restricts access to only those virtual networks explicitly granted permission. Regularly review and update the list of authorized virtual networks to maintain a strong security posture. This approach minimizes the attack surface and prevents unauthorized access to sensitive data processed by the Cognitive Services.

## Response

Login to Azure portal Navigate to 'Azure AI services' Click on the reported Azure AI service Configure Private endpoint connections under 'Networking' from left panel
