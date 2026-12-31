# Azure Microsoft Defender for Cloud system updates monitoring is set to disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_POLICY_ASSIGNMENT
Clouds: AZURE
FID: 60000087
FType: Azure Microsoft Defender for Cloud system updates monitoring is set to disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-microsoft-defender-for-cloud-system-updates-monitoring-is-set-to-disabled

## Description

Azure Virtual Machines with disabled Microsoft Defender for Cloud system updates monitoring are vulnerable to security threats. This misconfiguration leaves systems exposed to known vulnerabilities and exploits, hindering the timely application of critical security patches. Microsoft Defender for Cloud's system updates monitoring actively scans for and recommends updates to address security flaws in both Windows and Linux Virtual Machines. Disabling this feature prevents the detection and application of crucial security patches, potentially leading to successful exploitation of known vulnerabilities by attackers. Compromised systems could be used for data breaches, lateral movement within the cloud environment, or launching further attacks. The impact of this misconfiguration includes increased exposure to malware, ransomware, and other cyber threats. Failure to apply security updates can lead to significant data loss, financial losses, reputational damage, and regulatory non-compliance. Maintaining enabled system updates monitoring is critical for reducing the attack surface and improving the overall security posture. Implement a remediation strategy to enable Microsoft Defender for Cloud system updates monitoring on all Azure Virtual Machines. Regularly review and update the security settings for each Virtual Machine to ensure ongoing protection. Consider integrating this monitoring with automated patch management systems for streamlined updates and improved security.

## Remediation

Manual steps: Azure Policy Assignment - Manual remediation steps: Log in to the Azure portal Go to 'Microsoft Defender for Cloud' Select 'Environment Settings' Choose the reported subscription Click on the 'Security policy' under 'Policy settings' section Click on 'SecurityCenterBuiltIn' Select 'Parameters' tab Set the 'System updates should be installed on your machines' to 'AuditIfNotExists' If no other changes required then Click on 'Review + save'
