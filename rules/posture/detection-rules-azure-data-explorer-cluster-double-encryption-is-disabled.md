# Azure Data Explorer cluster double encryption is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KUSTO_CLUSTERS
Clouds: AZURE
FID: 60000622
FType: Azure Data Explorer cluster double encryption is disabled
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-data-explorer-cluster-double-encryption-is-disabled

## Description

Azure Data Explorer clusters lacking double encryption are vulnerable to data breaches. Disabling this feature reduces the overall security posture, increasing the risk of unauthorized access to sensitive data stored within the cluster. Double encryption, using service-managed keys, adds another layer of security beyond the default encryption. Without it, data at rest might be susceptible to attacks targeting the primary encryption layer, potentially leading to data exfiltration or modification. Compromise of the primary encryption keys could lead to complete data exposure. The impact of this misconfiguration is the potential for unauthorized access to sensitive data stored within the cluster. Enabling double encryption provides a critical defense-in-depth strategy, minimizing the impact of a potential compromise of the primary encryption keys. This ensures data remains protected even if the primary encryption layer is breached. To mitigate this, ensure double encryption is enabled on all Azure Data Explorer clusters. Regularly review cluster configurations and implement automated checks to verify the setting's status. Promptly address any instances where double encryption is disabled. For more details: https://learn.microsoft.com/en-us/azure/data-explorer/cluster-encryption-double

## Remediation

Manual steps: Azure Kusto Clusters - Manual remediation steps: Enabling double encryption is only possible during cluster creation. Once infrastructure encryption is enabled on your cluster, you can't disable it. To create Azure Data Explorer cluster with double encryption, follow below URL: https://learn.microsoft.com/en-us/azure/data-explorer/cluster-encryption-double NOTE: Using Infrastructure double encryption will have performance impact on the Azure Database for PostgreSQL server due to the additional encryption process.
