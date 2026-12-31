# Azure Storage account is not configured with private endpoint connection
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000746
FType: Azure Storage account is not configured with private endpoint connection
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-is-not-configured-with-private-endpoint-connection

## Description

Azure Storage accounts lacking private endpoint connections expose sensitive data to unauthorized access via the public internet. This misconfiguration increases the risk of data breaches and exfiltration. Azure Storage accounts are network services allowing access to data. Without private endpoint connections, these accounts are publicly accessible unless explicitly restricted by network security groups (NSGs). Untrusted IPs can directly access storage accounts, potentially leading to data theft, unauthorized modification, or denial-of-service attacks. The impact of this misconfiguration is significant data exposure, resulting in potential regulatory fines, reputational damage, and financial losses. Using private endpoints with restrictive NSGs ensures that only authorized virtual networks can access storage accounts, significantly reducing the attack surface. To mitigate this risk, configure private endpoint connections for all Azure Storage accounts. Restrict network access using NSGs to only allow traffic from trusted virtual networks. Regularly review and update network security rules to maintain a strong security posture.

## Remediation

Refer following URL for configuring Private endpoints on your Storage account: https://learn.microsoft.com/en-us/azure/private-link/create-private-endpoint-portal?#create-a-private-endpoint
