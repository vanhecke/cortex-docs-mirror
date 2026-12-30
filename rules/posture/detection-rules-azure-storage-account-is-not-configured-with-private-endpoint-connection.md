# Azure Storage account is not configured with private endpoint connection

ID: posture/detection-rules-azure-storage-account-is-not-configured-with-private-endpoint-connection
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Storage accounts lacking private endpoint connections expose sensitive data to unauthorized access via the public internet. This misconfiguration increases the risk of data breaches and exfiltration. Azure Storage accounts are network services allowing access to data. Without private endpoint connections, these accounts are publicly accessible unless explicitly restricted by network security groups (NSGs). Untrusted IPs can directly access storage accounts, potentially leading to data theft, unauthorized modification, or denial-of-service attacks. The impact of this misconfiguration is significant data exposure, resulting in potential regulatory fines, reputational damage, and financial losses. Using private endpoints with restrictive NSGs ensures that only authorized virtual networks can access storage accounts, significantly reducing the attack surface. To mitigate this risk, configure private endpoint connections for all Azure Storage accounts. Restrict network access using NSGs to only allow traffic from trusted virtual networks. Regularly review and update network security rules to maintain a strong security posture.

## Response

Refer following URL for configuring Private endpoints on your Storage account: https://learn.microsoft.com/en-us/azure/private-link/create-private-endpoint-portal?#create-a-private-endpoint
