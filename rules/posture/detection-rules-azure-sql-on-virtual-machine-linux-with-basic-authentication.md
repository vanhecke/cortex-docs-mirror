# Azure SQL on Virtual Machine (Linux) with basic authentication

ID: posture/detection-rules-azure-sql-on-virtual-machine-linux-with-basic-authentication
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure SQL databases hosted on Linux Virtual Machines using basic authentication are susceptible to brute-force attacks. Attackers can exploit this misconfiguration to gain unauthorized access to sensitive data. The service involves SQL Server running on an Azure Virtual Machine using the basic authentication method. This method lacks strong security controls, making it vulnerable to credential stuffing and brute-force attacks. Successful attacks could lead to data breaches, unauthorized database modifications, and complete server compromise. A successful attack could result in data exfiltration, data modification, or complete control of the database and potentially the Virtual Machine. Implementing strong authentication mechanisms like SSH keys significantly reduces the attack surface by eliminating the possibility of easily guessed or brute-forced credentials. To mitigate this risk, enforce SSH key-based authentication for all Azure Virtual Machines hosting SQL Server. Regularly review and update access controls, disabling basic authentication entirely. Implement robust logging and monitoring to detect suspicious login attempts promptly.

## Response

To configure existing Azure Virtual machine with SSH key authentication, Follow below URL: https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/vmaccess#update-ssh-key If changes are not reflecting you may need to take backup, Create new virtual machine with SSH key based authentication and delete the reported virtual machine.
