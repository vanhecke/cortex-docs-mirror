# Azure Virtual Desktop session host is not configured with managed identity
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_MACHINE
Clouds: AZURE
FID: 60000678
FType: Azure Virtual Desktop session host is not configured with managed identity
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-desktop-session-host-is-not-configured-with-managed-identity

## Description

Azure Virtual Desktop session hosts lacking managed identities present a significant security risk. Improper configuration exposes sensitive credentials, increasing the attack surface and the potential for unauthorized access. Azure Virtual Machines, specifically Virtual Desktop session hosts, rely on authentication for accessing various services. Without a managed identity, credentials are often hardcoded, increasing the risk of compromise if an attacker gains access to the host. This misconfiguration leaves the system vulnerable to credential theft and subsequent unauthorized access to cloud resources. The impact of this misconfiguration is potentially widespread. Attackers could leverage stolen credentials to move laterally within the cloud environment, potentially accessing sensitive data or disrupting services. Implementing managed identities eliminates the need for managing and securing these credentials, significantly reducing the attack surface and improving overall security posture. To mitigate this risk, configure a managed identity for each Azure Virtual Desktop session host. Regularly review and audit the assigned permissions to ensure they are least privilege. Employ strong monitoring and alerting mechanisms to detect any suspicious activity related to these virtual machines.

## Remediation

Log in to the Azure portal Navigate to Virtual machines dashboard Click on the reported Virtual machine Under Setting section, Click on 'Identity' Configure either 'System assigned' or 'User assigned' managed identity based on your requirement. Click on 'Save'
