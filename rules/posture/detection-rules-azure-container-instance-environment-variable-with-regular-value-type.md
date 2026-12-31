# Azure Container Instance environment variable with regular value type
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_CONTAINER_INSTANCES_CONTAINER_GROUP
Clouds: AZURE
FID: 60000603
FType: Azure Container Instance environment variable with regular value type
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-container-instance-environment-variable-with-regular-value-type

## Description

Azure Container Instances (ACI) employing environment variables with the 'value' property instead of 'secureValue' present a significant security risk. Using the 'value' property exposes sensitive data within environment variables, increasing the risk of data breaches if the ACI is compromised. Azure Container Instances utilize environment variables to provide configuration data to containers. The 'value' property stores data in plain text within the container's configuration, making it easily accessible to attackers who gain unauthorized access to the ACI. This misconfiguration exposes sensitive information such as passwords and API keys, potentially leading to unauthorized access and control of the application or underlying infrastructure. The impact of this misconfiguration can range from data breaches and application compromise to full infrastructure takeover. Storing sensitive information in plain text directly increases the attack surface and the likelihood of successful exploits. Best practices dictate using 'secureValue' to encrypt environment variables at rest, protecting sensitive information from unauthorized access even if the container is compromised. To mitigate this risk, all ACI environment variables containing sensitive information must utilize the 'secureValue' property. Regular audits of ACI configurations should be performed to identify and remediate any instances using the 'value' property for sensitive data. Implement robust access control mechanisms to limit access to ACI resources and enforce the use of 'secureValue' through automated checks and deployment pipelines.

## Remediation

Manual steps: Azure Container Instances Container Group - Manual remediation steps: Environment variables can only be configured with secure values at the time of container instance creation. It is not possible to modify environment variables once instance is created. Hence, it is suggested to delete an existing container instance having not configured with secure values and create a new container instance having required environment variables configured with secure values. Note: Backup or migrate data from the container instance before deleting it. To create a container instance with environment variables with secure value property; follow below URL: https://docs.microsoft.com/en-us/azure/container-instances/container-instances-environment-variables#secure-values To delete a reported container instance; follow below URL: https://docs.microsoft.com/en-us/azure/container-instances/container-instances-quickstart-portal#clean-up-resources
