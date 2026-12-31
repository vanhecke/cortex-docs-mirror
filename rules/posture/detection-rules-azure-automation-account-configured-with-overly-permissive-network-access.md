# Azure Automation account configured with overly permissive network access
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_AUTOMATION_ACCOUNT
Clouds: AZURE
FID: 60000703
FType: Azure Automation account configured with overly permissive network access
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-automation-account-configured-with-overly-permissive-network-access

## Description

Overly permissive network access to Azure Automation accounts allows unauthorized access and potential compromise of sensitive data and automation processes. This misconfiguration exposes the account to attacks from untrusted IPs, bypassing intended security controls. Azure Automation accounts, by default, can be accessible via public internet unless configured otherwise. This exposes the account to various attacks such as unauthorized access, data breaches, and lateral movement within the cloud environment. Attackers can exploit this misconfiguration to gain control over automation scripts, potentially impacting operational processes or deploying malware. The impact of this misconfiguration includes unauthorized access to automation accounts, data exfiltration, disruption of business-critical processes, and potential deployment of malicious scripts. Implementing restrictive network access significantly reduces the attack surface, minimizing the risk of compromise and ensuring only authorized entities can interact with the account. To mitigate this, enforce the principle of least privilege by using private endpoints for Azure Automation accounts. Restrict network access to only trusted IP addresses or virtual networks. Regularly review and update network configurations to maintain a strong security posture.

## Remediation

Manual steps: Azure Automation Account - Manual remediation steps: Log in to Azure Portal Go to Automation Account dashboard Click on the reported Automation account Under the 'Account Settings' menu, click on 'Networking' In 'Public access' tab, select 'Disable' for 'Public network access' In 'Private access' tab, Create a private endpoint with required parameters Click on 'Apply'
