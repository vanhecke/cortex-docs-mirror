# Azure Virtual Machine (Windows) secure boot feature is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60000708
FType: Azure Virtual Machine (Windows) secure boot feature is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-machine-windows-secure-boot-feature-is-disabled

## Description

Azure Virtual Machines (Windows) with the secure boot feature disabled represent a significant security risk. Disabling secure boot allows attackers to modify the boot process, potentially leading to unauthorized access and system compromise. The secure boot setting in Azure Virtual Machines controls the integrity of the boot process. A disabled secure boot allows malicious bootloaders or operating system modifications to be loaded, bypassing normal security checks. This opens the door to rootkits, bootkits, and other kernel-level malware, granting attackers complete control over the system. The impact of this misconfiguration is severe, potentially leading to data breaches, system hijacking, and complete loss of control over the Virtual Machine. Enabling secure boot ensures only authorized software is loaded during startup, significantly mitigating the risk of malicious code execution and enhancing the overall security posture. To remediate this, ensure that the 'secure boot' feature is enabled for all supported Azure Virtual Machines (Windows). For newly created Virtual Machines, enable this setting during deployment. While existing Virtual Machines without trusted launch enabled cannot be retroactively enabled, consider rebuilding these Virtual Machines with the secure boot feature enabled during creation. Regularly review Virtual Machine configurations to ensure secure boot remains active.

## Remediation

Log in to Azure portal Navigate to Virtual machines dashboard Click on the reported Virtual machine Select 'Configuration' under 'Settings' from left panel NOTE: Enabling Secure Boot will trigger an immediate SYSTEM REBOOT. On the 'Configuration' page, check 'Secure boot' under 'Security type' section Click 'Save'
