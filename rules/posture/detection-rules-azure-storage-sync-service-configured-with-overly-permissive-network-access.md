# Azure Storage Sync Service configured with overly permissive network access
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_SYNC
Clouds: AZURE
FID: 60000871
FType: Azure Storage Sync Service configured with overly permissive network access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-sync-service-configured-with-overly-permissive-network-access

## Description

Azure Storage Sync Services with public network access are vulnerable to unauthorized access. Malicious actors could exploit this misconfiguration to gain entry and potentially compromise the entire network. The Storage Sync Service manages registered servers and sync groups. Public network access exposes the service to brute-force attacks and other exploitation attempts from untrusted IPs. This bypasses network security controls, increasing the risk of data breaches and lateral movement within the environment. Compromise could lead to data exfiltration, service disruption, and significant financial losses. Restricting network access to authorized entities only, using private endpoints, minimizes the attack surface and improves the overall security posture. Implement private endpoints for Storage Sync Services. Restrict network access to only trusted IP addresses or virtual networks. Regularly review and update network configurations to maintain a strong security posture and prevent unauthorized access.

## Remediation

Log in to Azure Portal Go to Storage Sync Services dashboard Click on the reported Storage Sync Service Under the 'Settings' menu, click on 'Network' Under 'Allow access from' select 'Private endpoints only' Click on 'Private endpoint' and Create a private endpoint with required parameters Click on 'Save'
