# Azure Virtual Machine not protected with Azure Backup
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_RECOVERY_SERVICE_BACKUP_PROTECTED_ITEM
Clouds: AZURE
FID: 60000628
FType: Azure Virtual Machine not protected with Azure Backup
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-machine-not-protected-with-azure-backup

## Description

Azure Virtual Machines lacking Azure Backup protection are vulnerable to data loss. This exposes organizations to significant operational disruption and potential regulatory non-compliance. Azure Backup provides a crucial layer of data protection for Virtual Machines. Without it, accidental deletion, malware, or hardware failures could lead to irretrievable data loss. This lack of protection increases the risk of business interruption, financial losses, and reputational damage. Compromised data may also violate compliance mandates. The impact of this misconfiguration includes complete data loss for affected Virtual Machines, resulting in significant downtime and recovery costs. Implementing Azure Backup ensures business continuity by providing recovery options. This protects against various threats and guarantees compliance with data retention policies. To mitigate this risk, enable Azure Backup for all Virtual Machines. Regularly test backups to verify functionality and recovery capabilities. Ensure appropriate retention policies are in place to meet organizational and regulatory requirements.

## Remediation

Log in to Azure Portal and search for 'Virtual machines'. Select 'Virtual machines'. Select the reported Virtual machine. Under 'Backup + disaster recovery' select 'Backup'. In the 'Backup' pane, select a 'Recovery Services vault'. If no vault exists, click 'Create new' to make a new vault. Choose the appropriate 'Policy sub type'. It's recommended to select 'Enhanced'. Next, select or create a 'Backup Policy' that defines when backups will run and how long they will be kept. From the 'Disks' dropdown, check all the disks you want to back up. Also, check the 'Include future disks' box to ensure new disks are automatically included. Click 'Enable Backup'.
