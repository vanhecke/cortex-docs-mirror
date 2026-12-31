# OCI API Gateway is not configured with Network Security Groups
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_API_MANAGEMENT_API_GATEWAY
Clouds: OCI
FID: 60000962
FType: OCI API Gateway is not configured with Network Security Groups
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-api-gateway-is-not-configured-with-network-security-groups

## Description

Oracle Cloud Infrastructure (OCI) API Gateways lacking Network Security Group (NSG) configurations present a significant security risk. An unconfigured API Gateway exposes the entire API to unauthorized network access, potentially leading to data breaches or service disruptions. OCI API Gateways manage inbound and outbound network traffic for APIs. Without NSGs, any IP address can access the gateway. This misconfiguration exposes the API to attacks from untrusted IPs, potentially enabling attackers to exploit vulnerabilities or access sensitive data. Lack of granular control through NSGs increases the attack surface and compromises the security posture of the APIs. The impact of this misconfiguration includes unauthorized access to APIs, data breaches, and potential service disruptions. Implementing NSGs allows for granular control of network access to the API Gateway, reducing the attack surface and ensuring only authorized entities can interact with the APIs. This significantly enhances the security posture and reduces the risk of unauthorized access. To mitigate this, configure NSGs on all OCI API Gateways. Define specific rules to allow access only from trusted IP addresses and specific ports needed for legitimate API interactions. Regularly review and update these rules to maintain optimal security and adapt to changing network requirements.

## Remediation

Manual steps: OCI API Management API Gateway - Manual remediation steps: Log in to OCI console Go to Developer Services -> API Management -> Gateways Click on the reported Gateway Click on the 'Edit' button NOTE: Before you update API gateway with Network security group, make sure you have a restrictive Network Security Group already created with only specific traffic ports or with specific IP address range based on requirement. On the 'Edit gateway' dialog, select the 'Enable network security groups' and select the restrictive Network Security Group Click on the 'Save Changes' button.
