# Azure Virtual machine configured with public IP and serial console access
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60000829
FType: Azure Virtual machine configured with public IP and serial console access
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-machine-configured-with-public-ip-and-serial-console-access

## Description

Azure Virtual Machines with public IPs and enabled serial console access pose a significant security risk. Serial console access, when combined with a public IP address, allows unauthorized remote access to the Virtual Machine, bypassing typical network security controls. The serial console provides a direct connection to the Virtual Machine's serial port, offering a path for attackers to execute arbitrary code and gain elevated privileges. An attacker exploiting this misconfiguration could achieve complete control of the Virtual Machine, potentially leading to data breaches, lateral movement within the network, or denial-of-service attacks. The impact of this misconfiguration is substantial, ranging from unauthorized access and data exfiltration to complete system compromise. Restricting serial console access to trusted IPs mitigates this risk significantly. By limiting access, even with a public IP, only authorized personnel can utilize this feature. To remediate, disable serial console access for all Virtual Machines that do not require it. For those Virtual Machines that need serial console, restrict access to trusted IP addresses only. Regularly review and audit these configurations to maintain a secure environment and prevent unauthorized access.

## Remediation

To disable/restrict serial console access on the reported VM instance, follow bellow URL: https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/serial-console-enable-disable
