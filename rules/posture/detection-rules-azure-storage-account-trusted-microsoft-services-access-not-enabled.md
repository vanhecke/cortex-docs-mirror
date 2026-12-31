# Azure Storage Account 'Trusted Microsoft Services' access not enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60000292
FType: Azure Storage Account 'Trusted Microsoft Services' access not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-trusted-microsoft-services-access-not-enabled

## Description

Storage accounts lacking 'Trusted Microsoft Services' access enablement pose a significant security risk. Disabling this setting prevents legitimate Microsoft services from accessing storage accounts, impacting essential functionalities. Azure Storage Accounts rely on 'Trusted Microsoft Services' for various integrated services like Azure Backup and Azure Site Recovery. Restricting access to these services through network rules can disrupt operations and potentially lead to data unavailability or service disruption. Attackers could exploit this misconfiguration by hindering legitimate service access, creating operational challenges or denial-of-service conditions. The impact of this misconfiguration includes service outages, data inaccessibility, and operational disruptions. Enabling 'Trusted Microsoft Services' ensures seamless interaction with essential Microsoft services while leveraging strong authentication, minimizing security risks associated with overly restrictive network rules. It maintains operational integrity and prevents unintended service disruptions. To mitigate this, explicitly enable the 'Trusted Microsoft Services' setting on all Azure Storage Accounts. This allows authorized Microsoft services to access storage resources securely, without needing to configure extensive and potentially error-prone network rules. Regularly review and update the list of trusted services to maintain a secure configuration.

## Remediation

Log in to Azure Portal Navigate to Storage Accounts dashboard Select the storage account you need to modify Under 'Security + networking' section, Click on 'Networking' Under 'Firewalls and virtual networks' tab, Ensure that 'Enabled from selected virtual networks and IP addresses' is selected. Under 'Exceptions', Make sure that 'Allow Azure services on the trusted services list to access this storage account' is checked. Click on 'Save'
