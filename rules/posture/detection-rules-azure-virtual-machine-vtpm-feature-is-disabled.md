# Azure Virtual Machine vTPM feature is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60000707
FType: Azure Virtual Machine vTPM feature is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-machine-vtpm-feature-is-disabled

## Description

Azure Virtual Machines with disabled vTPM present a significant security risk. Disabling this feature weakens the security posture of the guest operating system, reducing its resistance to attacks. The vTPM provides crucial security enhancements, including measured boot and other OS security features requiring a TPM. Disabling it removes these protections, potentially allowing attackers to bypass security measures during boot or compromise the operating system more easily. Untrusted access or malicious code injection becomes significantly more likely without the vTPM's integrity checks. The impact of this misconfiguration is increased vulnerability to various attacks, including malware injection, unauthorized access, and data breaches. Enabling vTPM enhances security by verifying the integrity of the boot process and providing a secure environment for sensitive operations. This best practice helps maintain the confidentiality and integrity of the virtual machine and its data. To mitigate this risk, ensure all supported Azure Virtual Machines have the vTPM feature enabled. For newly created Virtual Machines, enable vTPM during provisioning. While enabling vTPM on existing Virtual Machines that lack trusted launch support isn't possible, carefully review and secure these Virtual Machines using alternative security measures. Regularly review and update security settings to maintain a robust security posture.

## Remediation

Manual steps: Azure Virtual Machine - Manual remediation steps: Log in to Azure portal Navigate to Virtual machines dashboard Click on the reported Virtual machine Select 'Configuration' under 'Settings' from left panel NOTE: Enabling vTPM will trigger an immediate SYSTEM REBOOT. On the 'Configuration' page, check 'vTPM' under 'Security type' section Click 'Save'
