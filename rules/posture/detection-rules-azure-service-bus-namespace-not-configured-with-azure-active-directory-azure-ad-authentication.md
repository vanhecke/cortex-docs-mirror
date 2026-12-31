# Azure Service bus namespace not configured with Azure Active Directory (Azure AD) authentication
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SERVICE_BUS_NAMESPACE
Clouds: AZURE
FID: 60000719
FType: Azure Service bus namespace not configured with Azure Active Directory (Azure AD) authentication
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-service-bus-namespace-not-configured-with-azure-active-directory-azure-ad-authentication

## Description

Azure Service Bus namespaces lacking Azure AD authentication are vulnerable to unauthorized access. Service Bus namespaces rely on authentication for secure access. Disabling Azure AD authentication and relying on local authentication methods like shared access signatures exposes the namespace to potential compromise via stolen or leaked credentials. Attackers could gain unauthorized access, leading to data breaches or service disruptions. The impact of this misconfiguration is substantial; unauthorized access could lead to data exfiltration, service disruption, or malicious modification of messages. Using Azure AD authentication enforces strong authentication, eliminating the need to manage and secure shared access signatures, thereby significantly reducing the attack surface. To mitigate this risk, configure all Azure Service Bus namespaces with Azure AD authentication. Disable local authentication methods such as shared access signatures. Regularly review and audit authentication configurations to ensure only authorized entities can access the namespace.

## Remediation

Manual steps: Azure Service Bus Namespace - Manual remediation steps: To configure Azure Active Directory (Azure AD) authentication and disable local authentication on existing Service bus, follow below URL instructions: https://docs.microsoft.com/en-us/azure/service-bus-messaging/disable-local-authentication
