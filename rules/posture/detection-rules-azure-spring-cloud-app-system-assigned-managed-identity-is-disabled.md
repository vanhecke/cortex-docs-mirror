# Azure Spring Cloud App system-assigned managed identity is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SPRING_CLOUD_APP
Clouds: AZURE
FID: 60000663
FType: Azure Spring Cloud App system-assigned managed identity is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-spring-cloud-app-system-assigned-managed-identity-is-disabled

## Description

Azure Spring Cloud applications lacking system-assigned managed identities represent a significant security risk. Disabling this feature necessitates storing credentials directly within application code, increasing the likelihood of compromise if the application is exploited. Azure Spring Cloud applications utilize managed identities to authenticate with Azure AD-supported services. Without a system-assigned managed identity, developers must embed credentials directly into their code. This practice exposes secrets, making the application vulnerable to data breaches if attackers gain access. Compromised credentials could lead to unauthorized access, data exfiltration, or complete system takeover. The impact of this misconfiguration includes increased attack surface and potential for data breaches. Implementing system-assigned managed identities significantly reduces the risk of credential exposure and simplifies security management. Leveraging managed identities enhances security posture by removing the need for manual credential management and reduces the potential impact of a compromise. To remediate this, enable system-assigned managed identities for all Azure Spring Cloud applications. This eliminates the need to hardcode credentials. Regularly review and audit application configurations to ensure all applications utilize this enhanced security mechanism.

## Remediation

To enable system-assigned managed identity on an existing Azure Spring Cloud app, follow the below URL: https://docs.microsoft.com/en-in/azure/spring-cloud/how-to-enable-system-assigned-managed-identity
