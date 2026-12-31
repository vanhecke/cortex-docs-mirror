# Azure Service bus namespace configured with overly permissive network access
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SERVICE_BUS_NAMESPACE
Clouds: AZURE
FID: 60000669
FType: Azure Service bus namespace configured with overly permissive network access
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-service-bus-namespace-configured-with-overly-permissive-network-access

## Description

Azure Service Bus namespaces with unrestricted network access are vulnerable to unauthorized access and data breaches. This misconfiguration exposes sensitive data to malicious actors. Service Bus namespaces, by default, allow internet access with valid authentication. However, this broad access increases the attack surface. Untrusted IPs can connect, potentially leading to data exfiltration, unauthorized message manipulation, or denial-of-service attacks. Restricting access enhances security. The impact of this misconfiguration includes data breaches, service disruption, and compliance violations. Restricting access to trusted IPs or virtual networks significantly reduces the risk of unauthorized access, protecting sensitive data and ensuring service availability. This best practice minimizes the potential for exploitation. Mitigate this risk by configuring an IP firewall to allow access only from specific trusted IP addresses or by integrating the Service Bus namespace with a Virtual Network. This limits access to authorized entities only, enhancing security posture and reducing the risk of unauthorized access.

## Remediation

Manual steps: Azure Service Bus Namespace - Manual remediation steps: To restrict Service bus namespace access to only a set of IPv4 addresses or IPv4 address ranges; follow below URL: https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-ip-filtering To restrict Service bus namespace access with a virtual network; follow below URL: https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-service-endpoints
