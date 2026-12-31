# Azure Virtual Machine (Linux) does not authenticate using SSH keys
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60000612
FType: Azure Virtual Machine (Linux) does not authenticate using SSH keys
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-machine-linux-does-not-authenticate-using-ssh-keys

## Description

Azure Virtual Machines (Linux) lacking SSH key authentication are vulnerable to brute-force attacks. Basic authentication exposes these machines to unauthorized access attempts. The service, Azure Virtual Machines, allows for both password-based and SSH key-based authentication. Disabling password authentication and relying solely on SSH keys significantly reduces the attack surface. Attackers can easily exploit weak or default passwords through brute-force attacks, gaining unauthorized access and potentially compromising sensitive data. A successful brute-force attack can lead to data breaches, unauthorized modifications, and system compromise. Using SSH keys mandates stronger authentication, making brute-forcing significantly more difficult and enhancing overall security posture. This is a crucial best practice for securing Linux-based Virtual Machines. To mitigate this misconfiguration, enforce SSH key-based authentication only on all Azure Virtual Machines. Disable password authentication completely. Regularly review and update SSH keys, and use strong, unique keys. Monitor for failed login attempts to detect potential brute-force attacks.

## Remediation

Manual steps: Azure Virtual Machine - Manual remediation steps: To configure existing Azure Virtual machine with SSH key authentication, Follow below URL: https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/vmaccess#update-ssh-key If changes are not reflecting you may need to take backup, You may need to create new virtual machine with SSH key based authentication and delete the reported virtual machine.
