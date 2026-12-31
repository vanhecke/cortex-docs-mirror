# Azure Container Instance not configured with the managed identity
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_CONTAINER_INSTANCES_CONTAINER_GROUP
Clouds: AZURE
FID: 60000604
FType: Azure Container Instance not configured with the managed identity
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-container-instance-not-configured-with-the-managed-identity

## Description

Azure Container Instances (ACI) lacking managed identities present a significant security risk. Without a managed identity, developers are forced to embed credentials directly within their containerized applications. Azure Container Instances rely on managed identities for secure authentication within Azure Active Directory. Failing to configure this setting exposes sensitive application secrets, increasing the risk of unauthorized access, data breaches, and lateral movement within the cloud environment. Attackers could exploit these embedded credentials to gain control of ACI instances. The impact of this misconfiguration could be substantial, leading to compromised applications, data exfiltration, and potential service disruptions. Implementing managed identities is crucial for adhering to the principle of least privilege and eliminating the need for hardcoded credentials. This significantly reduces the attack surface and strengthens overall security posture. To mitigate this risk, ensure all ACI deployments leverage managed identities. This involves configuring the appropriate identity type (system-assigned or user-assigned) during deployment. Regularly review and audit ACI configurations to confirm compliance and promptly address any misconfigurations identified.

## Remediation

Manual steps: Azure Container Instances Container Group - Manual remediation steps: To enable managed identity on your container instance; follow below URL: https://docs.microsoft.com/en-us/azure/container-instances/container-instances-managed-identity
