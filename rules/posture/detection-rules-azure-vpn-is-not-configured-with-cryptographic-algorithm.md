# Azure VPN is not configured with cryptographic algorithm
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VPN_GATEWAY_CONNECTION
Clouds: AZURE
FID: 60000085
FType: Azure VPN is not configured with cryptographic algorithm
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-vpn-is-not-configured-with-cryptographic-algorithm

## Description

Azure Virtual Machines using VPN gateways configured without specifying cryptographic algorithms are vulnerable to attacks. Failure to define custom IPsec/IKE policies with strong cryptographic algorithms leaves the VPN gateway susceptible to exploitation using weaker, easily cracked cipher suites. Azure VPN Gateways utilize IPsec and IKE protocols for secure communication. The default algorithm settings might not meet the organization's security requirements or compliance standards. Attackers could exploit weaker algorithms to intercept or decrypt VPN traffic, leading to data breaches and unauthorized access. A misconfiguration in VPN gateway cryptographic settings results in significant security risks, including data breaches, unauthorized access to sensitive resources, and potential compliance violations. Implementing strong cryptographic algorithms ensures data confidentiality and integrity, protecting the organization from various attacks and fulfilling regulatory mandates. To mitigate this risk, enforce a policy mandating the use of strong cryptographic algorithms like AES-256 and SHA-256 within custom IPsec/IKE policies for all Azure VPN gateways. Regularly review and update these policies to incorporate the latest security best practices and address emerging threats.

## Remediation

Follow Microsoft Azure documentation and setup your respective VPN connections using strong recommended cryptographic requirements. FMI: https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-compliance-crypto#cryptographic-requirements
