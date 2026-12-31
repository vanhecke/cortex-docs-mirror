# Azure Microsoft Defender for Cloud JIT network access monitoring is set to disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_POLICY_ASSIGNMENT
Clouds: AZURE
FID: 60000091
FType: Azure Microsoft Defender for Cloud JIT network access monitoring is set to disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-jit-network-access-monitoring-is-set-to-disabled

## Description

Azure Virtual Machines with Just-in-Time (JIT) network access monitoring disabled are vulnerable to unauthorized access. This misconfiguration exposes the Virtual Machines to potential attacks. JIT network access enhances Virtual Machine security by restricting inbound network access to only authorized users and during specific time periods. Disabling this feature leaves open ports constantly accessible, increasing the attack surface and the risk of brute-force attacks or unauthorized access. Attackers could exploit this to gain control of the Virtual Machine. The impact of this misconfiguration includes compromised Virtual Machines, data breaches, and lateral movement within the environment. Enabling JIT access limits exposure, reducing the likelihood of successful attacks and improving the overall security posture. It ensures only authorized users can access Virtual Machines at necessary times, thus minimizing risk. To mitigate this, ensure JIT network access monitoring is enabled for all Azure Virtual Machines. Configure appropriate time windows and authorized users for each Virtual Machine. Regularly review and update these settings to maintain optimal security and adapt to changing needs.

## Remediation

Manual steps: Azure Policy Assignment - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Choose the reported subscription Click on the 'Security policy' under 'Policy settings' section Click on 'SecurityCenterBuiltIn' Select 'Parameters' tab Set the 'Management ports of virtual machines should be protected with just-in-time network access control' to 'AuditIfNotExists' If no other changes required then Click on 'Review + save'
