# Azure Spring Cloud service is not configured with virtual network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SPRING_CLOUD_SERVICE
Clouds: AZURE
FID: 60000677
FType: Azure Spring Cloud service is not configured with virtual network
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-spring-cloud-service-is-not-configured-with-virtual-network

## Description

Azure Spring Cloud services deployed outside a virtual network are directly exposed to the internet, increasing the risk of unauthorized access and data breaches. This misconfiguration leaves applications and their runtime vulnerable to attacks from untrusted IPs. Azure Spring Cloud's integration with virtual networks provides a critical security boundary. Without this isolation, applications lack protection from internet-based threats. Attackers could exploit publicly exposed services, leading to data exfiltration, application compromise, or complete service disruption. The impact of this misconfiguration includes increased attack surface, potential data breaches, and compromised application integrity. Enforcing network isolation via virtual networks is crucial for reducing the risk of unauthorized access and maintaining the confidentiality, integrity, and availability of applications. To mitigate this risk, ensure all Azure Spring Cloud services are deployed within a virtual network. Configure appropriate network security groups (NSGs) to control inbound and outbound network traffic. Regularly review and update NSG rules to maintain a strong security posture and only allow necessary traffic.

## Remediation

You can select your Azure virtual network only when you create a new Azure Spring Cloud service instance. You cannot change to use another virtual network after Azure Spring Cloud has been created. To resolve this alert create a new Spring Cloud service configuring virtual network, migrate all data to newly created Spring Cloud service and then delete the reported Spring Cloud service. To create a new Spring Cloud service with virtual network, follow the below URL: https://docs.microsoft.com/en-us/azure/spring-cloud/how-to-deploy-in-azure-virtual-network?tabs=azure-portal NOTE: Azure Virtual network feature is not available to Basic tier Spring Cloud services.
