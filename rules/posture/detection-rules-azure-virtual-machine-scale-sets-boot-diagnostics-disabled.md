# Azure Virtual Machine scale sets Boot Diagnostics Disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE_SCALE_SET
Clouds: AZURE
FID: 60000480
FType: Azure Virtual Machine scale sets Boot Diagnostics Disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-machine-scale-sets-boot-diagnostics-disabled

## Description

Azure Virtual Machine scale sets lacking Boot Diagnostics enablement pose a significant security risk by hindering troubleshooting capabilities during boot failures. Disabling this feature prevents the capture of screenshots and console output crucial for diagnosing issues, impacting incident response and recovery efforts. Boot Diagnostics, a setting within Azure Virtual Machine scale sets, allows capturing diagnostic information such as screenshots and console logs during the VM's startup process. Disabling this setting prevents access to this vital information, making it difficult to investigate boot failures, potential misconfigurations, or attacks targeting the Virtual Machine's startup sequence. This lack of visibility could lead to prolonged downtime and increased difficulty in identifying the root cause of issues, potentially enabling attackers to maintain persistence undetected. The impact of this misconfiguration is prolonged downtime and increased difficulty in resolving boot-related issues for Virtual Machines within the scale set. Effective troubleshooting is hampered, increasing Mean Time To Resolution (MTTR) and potentially exposing the organization to prolonged service disruptions or security breaches. Enabling Boot Diagnostics provides essential diagnostic data, enabling faster remediation and minimizing the impact of incidents. To mitigate this risk, enable Boot Diagnostics on all Azure Virtual Machine scale sets. This involves navigating to the scale set's configuration in the Azure portal and activating the Boot Diagnostics setting. Regularly review the diagnostic logs to ensure the functionality remains active and available for troubleshooting. Implement monitoring to alert on any instances where Boot Diagnostics becomes disabled.

## Remediation

Log in to the Azure Portal. Navigate to your Virtual Machine Scale Set service dashboard. Select the reported virtual machine scale sets. In the left menu, scroll down to the 'Help' section and select 'Boot diagnostics'. Select either of 'Enable with managed storage account' (Recommended) or 'Enable with custom storage account' and provide the storage account details. Click on 'Apply' button.
